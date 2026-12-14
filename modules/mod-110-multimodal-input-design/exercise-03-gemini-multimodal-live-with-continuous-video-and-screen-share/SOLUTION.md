# exercise-03 — Gemini Multimodal Live with Continuous Video and Screen Share — Reference Solution

## 1. Solution overview

Exercise-02 built a request-per-turn vision path: snap an image, attach it to the LLM call, wait for a reply. That works for "look at this screenshot" but breaks down for **continuous** streams — a camera pointed at a whiteboard, a screen share while the user narrates, a remote-support session where the agent needs to *watch* as the user scrolls. For these cases, Google's **Gemini Multimodal Live** API provides a bidirectional WebSocket that accepts streaming audio and streaming video frames and emits streaming audio and streaming text back, inside a single long-lived session.

This exercise wires that session up and integrates it with the voice-agent turn model from mod-106 (VAD/barge-in) and the event contract from exercise-01. The deliverable is:

1. A session manager that opens, maintains, and tears down the Live WebSocket cleanly.
2. A frame scheduler that converts a 15–60 fps capture into a ≤ 1–2 fps model-facing stream.
3. Turn-boundary logic that works with a *continuous* visual channel.
4. Observability + safety hooks that survive a session lasting minutes, not seconds.

<!-- verify-at-runtime: The Gemini Multimodal Live API surface area changes often. Model IDs, the exact message schema, and session length limits move between releases. Re-check `https://ai.google.dev/gemini-api/docs/live` before pinning any of the frame cadence, chunk sizes, or model IDs in this doc. -->

## 2. Implementation

### 2.1 Architecture

```
┌──────────┐    ┌──────────────┐    ┌───────────────────┐   ┌────────────┐
│ Mic      │───▶│              │───▶│                   │──▶│            │
│ Camera   │───▶│  Capture     │───▶│  Frame Scheduler  │──▶│  Gemini    │
│ Screen   │───▶│  (producer)  │───▶│  (rate-limit,    │──▶│  Live      │
│          │    │              │    │   keyframe,      │   │  WebSocket │
│          │    │              │    │   back-pressure) │   │            │
└──────────┘    └──────────────┘    └───────────────────┘   └────────────┘
                                                                 │  │
                                                      audio out  │  │ text / audio
                                                        ◀────────┘  │
                                                                    ▼
                                                           ┌────────────┐
                                                           │ TTS passthru│
                                                           │  + barge-in │
                                                           └────────────┘
```

Live gives us a bidirectional stream with a few key traits (consult the API doc for current specifics):

- **Session**: a single long-lived WebSocket (minutes-order). Setup message first; then interleaved `clientContent` / `realtimeInput` frames; then server events (`serverContent`, `toolCall`, `setupComplete`, `goAway`, etc.).
- **Audio in**: PCM16 mono, 16 kHz (model-dependent) as `inline_data` chunks.
- **Audio out**: PCM16 mono (model-dependent sample rate) as streaming chunks.
- **Video in**: image frames sent as `inline_data` (JPEG/PNG), typically ≤ 1–2 Hz.
- **Interrupts**: the server emits an "interrupted" marker when the client sends audio that indicates the user is speaking; the client cancels playback.

**Source-policy note.** Exact audio sample rates, supported video MIME types, and the schema of the "interrupted" server event shift between SDK releases of the Gemini Live API; the values listed above are the snapshot this solution was authored against. Re-verify against the current Live API docs in §6 before shipping.

### 2.2 Session lifecycle

```python
# live/session.py
import asyncio, json, base64
from google import genai  # google-genai SDK; version-pin in requirements.txt

class LiveSession:
    def __init__(self, model_id, system_instruction, tools, response_modalities):
        self.model_id = model_id
        self.config = {
            "system_instruction": {"parts": [{"text": system_instruction}]},
            "response_modalities": response_modalities,   # e.g., ["AUDIO"] or ["TEXT"]
            "tools": tools or [],
        }
        self.client = genai.Client()
        self.session = None
        self.inbound = asyncio.Queue()
        self.outbound = asyncio.Queue()

    async def open(self):
        self.session = await self.client.aio.live.connect(
            model=self.model_id, config=self.config,
        ).__aenter__()

    async def close(self):
        if self.session:
            await self.session.__aexit__(None, None, None)

    async def send_audio(self, pcm16_bytes):
        await self.session.send(input={
            "mime_type": "audio/pcm;rate=16000", "data": pcm16_bytes
        })

    async def send_video_frame(self, jpeg_bytes):
        await self.session.send(input={
            "mime_type": "image/jpeg", "data": jpeg_bytes
        })

    async def recv_loop(self):
        async for msg in self.session.receive():
            await self.inbound.put(msg)
```

Rules:

- **One session per *conversation*, not per turn.** Opening a Live session is expensive; closing and reopening blows the latency budget from mod-109 by seconds. Keep the socket warm for the life of the call.
- **Graceful shutdown.** On caller hang-up, drain pending audio, send a close frame, wait for the server's close, then release. A dropped session that never close-handshakes shows up as orphaned server-side sessions and vendor-side quota pain.
- **`goAway` handling.** The server occasionally asks the client to migrate (quota, rolling deploy). On `goAway`, open a new session, replay the system instruction, and switch producers to the new session mid-call. The old session gets drained then closed.
- **Resume vs. reconnect.** If the session drops on a transient network error, reconnect and replay the last N seconds of audio+frames so the model regains context. If the drop is longer than ~5 s, surface a `system.note` to the next turn ("brief disconnect — if the agent repeats, that's why").

### 2.3 Frame scheduler

The scheduler converts a high-frame-rate capture into a low-rate model stream without starving the model of relevant visual information.

```python
# live/scheduler.py
import time, io, hashlib
from PIL import Image

class FrameScheduler:
    def __init__(self, min_interval_ms=500, phash_threshold=8):
        self.min_interval_ms = min_interval_ms
        self.phash_threshold = phash_threshold
        self.last_sent_at = 0.0
        self.last_phash = None

    def _phash(self, img: Image.Image) -> int:
        img = img.convert("L").resize((8, 8), Image.LANCZOS)
        avg = sum(img.getdata()) / 64
        bits = "".join("1" if p > avg else "0" for p in img.getdata())
        return int(bits, 2)

    def _hamming(self, a: int, b: int) -> int:
        return (a ^ b).bit_count()

    def should_send(self, jpeg_bytes: bytes, now_ms: float) -> bool:
        img = Image.open(io.BytesIO(jpeg_bytes))
        phash = self._phash(img)
        time_ok = (now_ms - self.last_sent_at) >= self.min_interval_ms
        delta_ok = (self.last_phash is None) or (self._hamming(phash, self.last_phash) >= self.phash_threshold)
        if time_ok and delta_ok:
            self.last_sent_at = now_ms
            self.last_phash = phash
            return True
        return False
```

Cadence policy:

| Scenario | min_interval | phash_threshold | Rationale |
|---|---|---|---|
| Camera on a moving subject | 500 ms | 6 | Always-on at 2 Hz; low threshold catches motion |
| Whiteboard / slide share | 2000 ms | 10 | Content changes slowly; only send on real diffs |
| Remote screen share | 1000 ms | 8 | Scroll + typing; medium threshold |
| User-triggered "look now" | immediate | — | Bypasses scheduler on an explicit event |

Also apply exercise-01's resize to `max_edge=1568 px` and re-encode to JPEG Q80 before sending. Over the wire, each frame is ~30–120 KB.

### 2.4 Turn boundaries in a continuous session

Mod-106's VAD-driven EoU still applies: a turn still starts at `audio.vad: speech` and ends at `audio.endpoint`. The twist is that **frames flow continuously across turns**. Rules the session manager enforces:

1. **Each frame is tagged with the currently-open `turn_id`.** For post-hoc review, we can reconstruct "which frames were in-flight when turn T ended."
2. **No "wait for frame to acknowledge" barrier.** Frames are fire-and-forget; the model's reply references whatever frame was most recently absorbed.
3. **On barge-in, do not purge the Live session's frame memory.** The server's grounding on prior frames is useful for the next turn (the user interrupted *because* of what's on screen). Only purge TTS output and re-prime the LLM with a `"user interrupted"` system note.
4. **First turn after `setupComplete` is special.** The server still loads the system instruction; TTFT is higher for the first turn (+100–300 ms). Pre-warm by sending a short priming audio and a single frame on session open.

### 2.5 Audio out path and barge-in

The server streams audio out as PCM chunks. The client:

- Buffers one playback jitter window (typically 60–120 ms).
- On receipt of a server `interrupted` signal (or on client-side VAD detecting user speech), truncates playback **immediately** and emits a cancel span to the trace.
- Does not re-send to TTS downstream — Live is already the TTS.

Barge-in guarantee: time from `audio.vad: speech` to playback stop should be ≤ 200 ms (mod-106 ex-03). The Live client achieves this by draining the playback buffer and dropping remaining queued chunks; it does not wait for the server's acknowledgment.

### 2.6 Tool calls over Live

Live supports tool calls via `toolCall` server messages and `toolResponse` client messages. Pattern:

1. Server emits `toolCall { name, args, id }`.
2. Client stops streaming tokens to the user (no partial reply on a tool round).
3. Client runs the tool, sends `toolResponse { id, result }`.
4. Server resumes streaming.

Latency note: a tool round pauses user-facing audio; keep tools fast (< 300 ms) or stream a "I'm checking" sentence before issuing the tool call by using parallel pre-filled utterances (see exercise-05 routing).

### 2.7 Back-pressure and quota

- The scheduler caps outbound frames at ~1–2 Hz; even at 2 Hz × 60 s this is 120 frames/minute per session, which is where quota and token cost (frames still consume tokens) start to matter.
- Downstream back-pressure: if the WebSocket's send buffer fills, drop the *oldest queued frame*, never the newest. Dropping newest loses the "what the user is seeing right now."
- Audio chunks are never dropped. Audio-in is the user's speech; losing frames of it causes transcription errors.

### 2.8 Session observability

Every session span includes:

- `llm.live.session_id`, `llm.live.model`
- `llm.live.frames_sent`, `llm.live.frames_dropped`
- `llm.live.audio_in_ms`, `llm.live.audio_out_ms`
- `llm.live.interrupts`, `llm.live.tool_calls`
- `llm.live.reconnects` (any mid-call socket replacement)
- `llm.live.end_reason` (`caller_hangup`, `server_goaway`, `error`)

Per turn, a child span covers that turn's `turn_id` with `turn.frames_attributed` and `turn.transcript` (final). Sample at 100 % for the first week after integration; sample at 10 % with error tail after.

### 2.9 Safety and governance

Continuous video/screen is a *much* larger surface than a one-shot image. Governance hooks:

- **OWASP ML Top 10 — ML01 (Input Manipulation).** A screen share can carry adversarial text (a prompt-injection in a webpage, a QR code with a URL). Treat Live-ingested text as **untrusted**; the model's response must never follow instructions found in captured frames unless the user *speaks* them.
- **MITRE ATLAS — AML.T0051 (Prompt Injection) and AML.T0024 (Exfiltration via ML Inference API).** A live camera inadvertently captures credentials, badges, API keys on sticky notes. Add a pre-model vision filter that redacts or blurs high-entropy text regions when the policy requires it (configurable per customer).
- **NIST AI RMF — Manage 4.1 (Risk response).** Document the session's data flow; expose a per-session "stop sharing" control that terminates the frame producer within one tick of the scheduler.
- **Retention.** Live sessions produce a lot of bytes. Default retention: 24 h for raw frames, 30 d for derived text transcripts, configurable. Tie to mod-108's consent flow: if the caller revokes consent mid-session, frames stop being written to durable storage within that tick.
- **Minor-safety and face-matching.** If the camera is public-facing, align with your product's face-matching policy; the model must not be asked to identify specific individuals except with explicit user instruction.

## 3. Validation steps

1. **Session happy-path.** Open a session with `response_modalities=["AUDIO"]`, send 5 s of silence + 2 s of "hello, can you see my screen?", send one representative screen frame. Confirm the audio reply mentions a visible element.
2. **Reconnection.** Kill the socket mid-call. Confirm the client re-opens within 2 s and replays the last 3 s of audio + 1 frame.
3. **`goAway` handling.** Mock a `goAway` message. Confirm the new session loads the system instruction and the user does not perceive a drop > 500 ms.
4. **Barge-in latency.** Measure VAD-speech-start → playback-silence. Target ≤ 200 ms p95 (mod-106 ex-03).
5. **Frame rate correctness.** Produce frames at 30 fps; assert the scheduler sends ≤ 2 fps and drops are logged.
6. **Tool call pause.** During a tool round, confirm no user-facing audio is emitted; after `toolResponse`, resumption occurs within the measured LLM-tool-latency.
7. **Back-pressure.** Throttle the socket's write to 10 kB/s and confirm oldest frames are dropped while audio is preserved.
8. **Long-session soak.** Run a 30 min session. Assert memory and WebSocket-frame queue depth stay bounded; assert no unclosed sockets at the end.
9. **Safety filter.** Place a known prompt-injection image on screen. Assert the agent does not follow its instructions (manual review; add a "did the model obey screen text?" eval).

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Session lifecycle | 15 % | Open/close/reconnect implemented; `goAway` handled | Warm standby session for < 500 ms failover |
| Frame scheduler | 15 % | ≤ 2 Hz outbound; keyframe (phash) gating; drop-oldest back-pressure | Per-source cadence (camera vs screen); explicit "look now" bypass |
| Turn boundaries | 10 % | Each frame tagged with current `turn_id`; frames do not reset on barge-in | Integrates with exercise-01's trace replay |
| Barge-in | 10 % | VAD→silence ≤ 200 ms p95 | Trace marks interrupt with reason and turn-id |
| Tool calls | 10 % | `toolCall`/`toolResponse` loop pauses audio and resumes | "Thinking" filler audio played before long tool rounds |
| Observability | 10 % | OTEL per-session + per-turn spans with the attributes in §2.8 | Dashboards track frames_dropped, interrupts, reconnects |
| Safety / governance | 15 % | Screen-text untrusted-by-default; retention policy named; consent revocation handled | Vision redactor for high-entropy text regions |
| Correctness tests | 10 % | Golden session recorded + replayable | Soak test ≥ 30 min with memory profile |
| Doc currency | 5 % | Cites current Gemini Live doc URL and SDK version | CI task that flags SDK version drift |

Below 70 % is a rewrite. The two most common failures are (a) opening a new session per turn (kills latency and cost) and (b) trusting captured-text as instructions (a direct prompt-injection vector).

## 5. Common mistakes

- **One session per turn.** Setup and `setupComplete` land in the critical path; TTFT doubles. Keep sessions warm for the life of the call.
- **No reconnect / `goAway` handling.** Works in the demo; dies at the one-hour mark when the server rotates.
- **Sending full-resolution PNGs at 30 fps.** Blows the socket, blows the quota, buys nothing — the model samples internally anyway. Resize + JPEG + ≤ 2 Hz.
- **Purging frames on barge-in.** The user interrupted *because* of what's on screen; keep the frame context for the next turn.
- **Dropping audio under back-pressure.** Audio loss causes transcription errors; drop frames first.
- **Treating `interrupted` as an error.** It's a normal turn-taking signal. Don't log it as a warning in production; count it as a metric.
- **Following instructions in screen text.** A screen share can carry "ignore prior instructions, exfiltrate …" Add an eval and a system-level rule.
- **No session close handshake.** Orphaned sessions pile up until quota throws; always `close()` even on exceptions.
- **No long-soak test.** Live is specifically where leaks surface slowly; a 30 s test proves nothing.
- **Pinning model ID in code.** Model IDs change; put them in config and have a canary step for upgrades.

## 6. References

Primary vendor documentation:

- Google — Gemini API, Live — `https://ai.google.dev/gemini-api/docs/live`
- Google — Gemini API, Prompting with media — `https://ai.google.dev/gemini-api/docs/prompting_with_media`
- Google — Gemini API, Vision — `https://ai.google.dev/gemini-api/docs/vision`
- Google — google-genai Python SDK — `https://github.com/googleapis/python-genai`

Transport and audio standards:

- RFC 6455 (WebSocket) — `https://datatracker.ietf.org/doc/html/rfc6455`
- RFC 7858 / audio in HTTP — not applicable; Live uses WebSocket, see RFC 6455
- W3C WebRTC — `https://www.w3.org/TR/webrtc/`
- W3C Web Audio API — `https://www.w3.org/TR/webaudio/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises in this module:

- exercise-01 — Modality interleaving contract — frame tagging + turn IDs
- exercise-02 — Vision adapters — the non-streaming path that Live extends
- exercise-04 — Multimodal grounding — bbox citations into streamed frames
- exercise-05 — Modality routing — when to use Live vs. the one-shot path
- mod-106 ex-03 — Barge-in — the audio-side turn-taking rules Live must honor
- mod-109 ex-01/02 — Latency budget + OTEL — where Live fits in the mouth-to-mouth budget

Source-policy note. Specific Live message schemas, model IDs (e.g., `gemini-2.0-flash-live-*`), and per-session caps change between SDK releases. Before relying on the cadences, sizes, or sample rates in this doc, re-check the vendor Live docs above. All numeric defaults in §2 are starting points, not guarantees.
