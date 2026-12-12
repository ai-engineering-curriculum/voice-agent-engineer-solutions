# exercise-05 — Wire Twilio Media Streams and ConversationRelay to a Voice Agent — Reference Solution

## 1. Solution overview

Twilio exposes two very different telephony-to-voice-agent surfaces, and a voice-agent engineer must be fluent in **when to use which**:

1. **Media Streams** — Twilio's WebSocket-based raw-audio bridge. Your server receives inbound audio as µ-law (G.711 PCMU) base64 frames and sends outbound audio back the same way. You own every downstream decision (STT, LLM, TTS, VAD, turn-taking). Maximum flexibility; maximum code.
2. **ConversationRelay** (TwiML `<ConversationRelay>`) — Twilio's higher-level bidirectional channel that bakes in STT (your choice of provider), TTS (your choice of provider), and real-time text transport to your backend over a WebSocket. Your backend sees *text* (from STT) and sends *text* (to TTS). You give up the audio path; you get the latency and ergonomics that Twilio has already optimized.

This solution walks through both: a Media Streams agent that streams µ-law to a Deepgram STT and plays TTS back, and a ConversationRelay agent that implements the same behavior on the higher-level surface. It also gives the decision matrix for choosing between them, the TwiML to wire each, the WebSocket protocol per surface, a validation plan, a rubric, and common mistakes.

The exercise is to **wire**, not just to describe. Reviewers will expect runnable or statically valid artifacts (TwiML, a websocket handler, environment config).

<!-- verify-at-runtime: all Twilio API shapes (TwiML verbs, event names, message JSON schemas) move; re-check against https://www.twilio.com/docs/voice/twiml/stream and https://www.twilio.com/docs/voice/twiml/connect/conversationrelay before shipping. -->

## 2. Implementation

### 2.1 The two surfaces — when each fits

| Dimension | Media Streams | ConversationRelay |
|---|---|---|
| What flows over the WebSocket | Raw µ-law base64 audio | STT transcripts + TTS instructions (text) |
| STT is | Your choice, your code | Twilio-plugged provider (Deepgram, Google, OpenAI) |
| TTS is | Your choice, your code | Twilio-plugged provider (Amazon, ElevenLabs, Google, OpenAI) |
| VAD / turn-taking | Your code | Twilio's interruption model + your "handoff" message |
| Latency budget | You own it end-to-end | Twilio owns STT→text→TTS; you add LLM latency |
| Fits best when | You have a custom STT / your own agent runtime (LiveKit Agents, Pipecat, bespoke) | You want to ship a working agent in days, don't need custom audio processing |
| Doesn't fit when | You're not ready to run an audio pipeline | You need word-level timestamps, raw audio for safety analysis, or your own custom STT integration |

A good mental model: **Media Streams is the audio bus; ConversationRelay is the agent socket.** Both are valid; the choice comes down to how much of the pipeline you want Twilio to own.

### 2.2 Wire 1 — Media Streams

**TwiML (served from `/voice` when Twilio hits your voice webhook):**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Start>
    <Stream url="wss://agent.example.com/twilio/media" track="inbound_track">
      <Parameter name="call_sid_tag" value="{{callSid}}"/>
    </Stream>
  </Start>
  <Say voice="Polly.Joanna">Hello. I'm connecting you to the assistant.</Say>
  <Pause length="60"/>
</Response>
```

Three things to notice:

- `<Start><Stream>` runs **in parallel** with the rest of the call. Audio continues to flow (`<Say>`, `<Pause>`, `<Dial>`), *and* a copy of the audio is forked to your WebSocket.
- `<Connect><Stream>` (not shown) forks the call into the WebSocket exclusively — Twilio will not play any other TwiML until the Stream ends. Use `<Connect>` when your agent owns the whole leg.
- The `<Parameter>` lets your WebSocket know the Twilio Call SID. The call SID is also in the first `start` event, but passing it explicitly removes ambiguity if you fork multiple streams from one call.

**WebSocket protocol — the six message types you handle** (each is JSON over the wire):

| Event | Direction | Payload |
|---|---|---|
| `connected` | Twilio → you | `{ "event":"connected", "protocol":"Call","version":"1.0.0" }` |
| `start` | Twilio → you | Call-level metadata: `streamSid`, `callSid`, media format (`audio/x-mulaw`, 8000 Hz), your custom parameters |
| `media` | Twilio → you (inbound) | `{ "event":"media","media":{"timestamp":"…","payload":"<base64 µ-law 20 ms>","chunk":"…","track":"inbound" }}` |
| `mark` | bidirectional | Used to synchronize your sent audio with playback timing (receive a `mark` back when the audio you sent has been *played*, not just received) |
| `stop` | Twilio → you | End of the stream (call hung up, TwiML advanced, etc.) |
| `media` | you → Twilio (outbound) | `{"event":"media","streamSid":"<id>","media":{"payload":"<base64 µ-law>"}}` — Twilio will play these frames into the call leg |
| `clear` | you → Twilio | Discard any already-buffered outbound audio (used for barge-in) |

**Python handler sketch (FastAPI + websockets):**

```python
# app.py (sketch) — Twilio Media Streams → Deepgram STT → OpenAI → ElevenLabs TTS

import asyncio, base64, json, os
from fastapi import FastAPI, WebSocket
from fastapi.responses import Response

TWIML = """<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Start>
    <Stream url="wss://{host}/twilio/media"/>
  </Start>
  <Say>Connecting you now.</Say>
  <Pause length="60"/>
</Response>""".strip()

app = FastAPI()

@app.post("/voice")
async def voice_webhook(request):
    return Response(
        content=TWIML.format(host=request.url.hostname),
        media_type="application/xml",
    )

@app.websocket("/twilio/media")
async def media_ws(ws: WebSocket):
    await ws.accept()
    stream_sid = None

    # STT, LLM, TTS clients would be opened here (dependency-injected).
    stt_in = asyncio.Queue()
    tts_out = asyncio.Queue()

    async def pump_stt():
        """Consume µ-law frames from the queue, forward to streaming STT."""
        # (use Deepgram/Google streaming here; this is a stub)
        while True:
            frame = await stt_in.get()
            if frame is None:
                return
            # ...forward to STT...

    async def pump_tts():
        """Consume TTS µ-law frames, write them back on the WS."""
        while True:
            audio_mulaw = await tts_out.get()
            if audio_mulaw is None:
                return
            await ws.send_text(json.dumps({
                "event": "media",
                "streamSid": stream_sid,
                "media": {"payload": base64.b64encode(audio_mulaw).decode()},
            }))

    stt_task = asyncio.create_task(pump_stt())
    tts_task = asyncio.create_task(pump_tts())

    try:
        async for raw in ws.iter_text():
            msg = json.loads(raw)
            ev = msg.get("event")
            if ev == "start":
                stream_sid = msg["start"]["streamSid"]
            elif ev == "media":
                mulaw = base64.b64decode(msg["media"]["payload"])
                await stt_in.put(mulaw)
            elif ev == "stop":
                break
    finally:
        await stt_in.put(None)
        await tts_out.put(None)
        await asyncio.gather(stt_task, tts_task, return_exceptions=True)
```

**Audio format reminders:**

- Media Streams audio is **G.711 µ-law, 8000 Hz, mono**, 20 ms frames (160 bytes decoded, ~214 bytes base64). This is the PSTN codec; it is *not* Opus. Any STT or TTS you pair must support µ-law at 8 kHz (most do; if not, resample to 16 kHz linear PCM on your side before feeding).
- When you send TTS back, Twilio expects the same encoding (µ-law, 8 kHz). Resample from 16 kHz / 24 kHz TTS output before you push into the WS.
- Outbound payload is base64 of raw µ-law, not of a WAV container. Do not include a WAV header.

**Barge-in with Media Streams.** When your STT detects the user starting to speak while TTS is playing, send `{"event":"clear","streamSid":"…"}` to drop Twilio's outbound buffer, then stop feeding further TTS frames. See exercise mod-106 ex-03 for the agent-side cancel-TTS logic.

### 2.3 Wire 2 — ConversationRelay

**TwiML:**

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Response>
  <Connect>
    <ConversationRelay
        url="wss://agent.example.com/cr"
        welcomeGreeting="Hi, I'm your assistant. How can I help?"
        language="en-US"
        voice="Polly.Joanna-Neural"
        transcriptionProvider="Deepgram"
        ttsProvider="Amazon"
        interruptible="true"/>
  </Connect>
</Response>
```

**WebSocket protocol — the message types to handle:**

| Message type | Direction | Payload |
|---|---|---|
| `setup` | Twilio → you | Call metadata: `callSid`, `from`, `to`, `direction`, language, selected STT/TTS |
| `prompt` | Twilio → you | A completed user utterance (text). Fields include `voicePrompt`, `lang`, `last` (bool) |
| `interrupt` | Twilio → you | The user began speaking while TTS was playing. The TTS was cut. |
| `dtmf` | Twilio → you | User pressed a DTMF key (see exercise-06) |
| `text` | you → Twilio | Agent reply — Twilio renders it to audio with the configured TTS. `{"type":"text","token":"<chunk>","last":<bool>}` |
| `end` | you → Twilio | End the call; sets a final `handoffData` or `endSession` reason |
| `handoff` | you → Twilio | Hand off to another TwiML (e.g., a human agent `<Dial>`) |

**Python handler sketch:**

```python
# app_cr.py — ConversationRelay handler

from fastapi import FastAPI, WebSocket
import json

app = FastAPI()

@app.websocket("/cr")
async def cr_ws(ws: WebSocket):
    await ws.accept()
    history = []

    try:
        async for raw in ws.iter_text():
            msg = json.loads(raw)
            t = msg.get("type")
            if t == "setup":
                call_sid = msg["callSid"]
                history.append({"role": "system", "content": SYSTEM_PROMPT})
            elif t == "prompt":
                if not msg.get("last"):
                    continue    # wait for the final transcript
                user_text = msg["voicePrompt"]
                history.append({"role": "user", "content": user_text})

                # Stream LLM reply tokens; send each chunk to Twilio.
                async for tok in stream_llm(history):
                    await ws.send_text(json.dumps({
                        "type": "text",
                        "token": tok,
                        "last": False,
                    }))
                # End of this turn — flush and let TTS finalize.
                await ws.send_text(json.dumps({
                    "type": "text",
                    "token": "",
                    "last": True,
                }))
                history.append({"role": "assistant", "content": _joined_reply})
            elif t == "interrupt":
                # User barge-in. Stop generating the current reply.
                _cancel_in_flight_llm()
            elif t == "dtmf":
                _handle_dtmf(msg["digit"])
    finally:
        pass
```

The important invariants:

- You receive **text**, not audio. Your "agent" is an LLM over a chat history; Twilio owns STT→text and text→TTS.
- The `last: true` field on an outbound `text` message tells Twilio "this is the final chunk of this turn; render and play." Until then Twilio is accumulating.
- Barge-in is "free" — Twilio surfaces `interrupt` to you when the user speaks over the TTS. Your job is to cancel the in-flight LLM stream and return to listening.
- DTMF comes through as a `dtmf` message. You decide whether to interpret it as a menu press, a password digit, etc. (see exercise-06).

### 2.4 Decision matrix — Media Streams vs ConversationRelay

| Dimension | Weight | Media Streams | ConversationRelay |
|---|---|---|---|
| Time to first working call | 15 % | − (days of plumbing) | ++ (hours) |
| Latency floor (mouth-to-ear) | 20 % | ++ You own every ms | + Twilio's STT/TTS are tuned but there's one extra hop |
| Custom STT | 15 % | ++ | + (bounded to supported providers) |
| Custom TTS | 10 % | ++ | + (bounded to supported providers) |
| Custom VAD / turn-taking | 10 % | ++ | − (Twilio owns it) |
| Word-level timestamps + raw audio for safety/eval | 10 % | ++ | − (text-only) |
| Billing model | 5 % | Media + voice minutes | Media + voice + CR minutes (higher per-minute) |
| Interruptible out of the box | 5 % | − (you implement) | ++ (built-in) |
| DTMF | 5 % | ~ (you parse RFC 2833 inband or configure `<Stream track>`) | ++ (surfaced as `dtmf` messages) |
| Observability | 5 % | ~ (your logs) | + (Twilio console shows transcripts + events) |

**Default recommendation.** If you are building a bespoke agent runtime (LiveKit Agents, Pipecat, your own), take **Media Streams**. If you are building a product and the agent is just one piece, take **ConversationRelay**. Both are valid. Pick on the axis you care most about (control vs. speed-to-ship) and name the flip conditions.

### 2.5 Shared concerns

Regardless of which surface you use:

- **Validate `X-Twilio-Signature`** on the voice webhook. Without it, anyone on the internet who guesses your URL can trigger your agent. (`https://www.twilio.com/docs/usage/webhooks/webhooks-security`)
- **Serve TwiML over HTTPS**, not HTTP. Twilio will fetch `http://` URLs but SRTP keying for any downstream WebRTC leg assumes the control plane is secure.
- **WebSocket must be `wss://`.** Twilio refuses plaintext WebSockets.
- **Set a call timeout.** Any TwiML with `<Pause length="60"/>` is bounded; TwiML with `<Connect>` is unbounded until the WS closes. Have a server-side max duration (default 15–30 min) to protect against stuck connections.
- **Handle connection churn.** The WS can disconnect mid-call; Twilio will retry once. Your handler must be idempotent on `start`.
- **Correlate call SID → log trace.** Every log line in your agent must carry the Twilio Call SID. Debugging cross-vendor without this is painful.

## 3. Validation steps

1. **Local webhook with ngrok/Cloudflare Tunnel.** Point your Twilio number's voice webhook at your tunnel; call the number from a phone; confirm you hear the TwiML `<Say>`.
2. **Media Streams: audio round-trip.** Connect the WS; log the first `media` frames; base64-decode one; convert µ-law to WAV with `sox -t raw -r 8000 -c 1 -e u-law in.ulaw out.wav`; verify the audio is intelligible.
3. **Media Streams: TTS playback.** From your handler, send a hardcoded µ-law clip (e.g., a "test" tone or a prerecorded greeting). Confirm you hear it on the phone.
4. **ConversationRelay: prompt flow.** Call the number, speak a sentence, confirm your WS receives a `prompt` message with `voicePrompt` set to a transcript. Reply with a `text` message; confirm the TTS plays on the phone.
5. **Barge-in (both surfaces).** Start a long TTS response. Begin speaking mid-response. For Media Streams, confirm your STT detects it and your handler sends `clear`. For ConversationRelay, confirm you receive an `interrupt`.
6. **DTMF (both surfaces).** Press `5` on the keypad mid-call. Media Streams: confirm the µ-law inband DTMF tone shows up — you may need `<Start><Stream track="both"/>` and an RFC 4733 handler. ConversationRelay: confirm a `dtmf` message arrives with `digit:"5"`.
7. **Webhook signature.** Send a POST to `/voice` with an invalid `X-Twilio-Signature`; confirm your handler returns `403`.
8. **Resilience drill.** Kill the WS mid-call. Confirm Twilio reconnects once; confirm your handler re-initializes from the `start` event; confirm the user hears a smooth continuation (or a graceful "we're reconnecting" message).

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Surface choice | 15 % | Candidate picks one surface with a one-paragraph rationale that references latency, control, and speed-to-ship | Decision matrix with ≥5 weighted dimensions and flip conditions |
| TwiML correctness | 10 % | Valid XML; webhook returns 200 with the TwiML body; HTTPS | Uses `<Connect>` vs `<Start>` deliberately; passes custom `<Parameter>` or `welcomeGreeting` |
| WebSocket handshake | 10 % | Handler accepts WSS; logs `start`/`setup` event | Handles reconnection and `stop` events cleanly |
| Audio I/O (Media Streams) | 15 % | Candidate decodes µ-law frames + encodes outbound µ-law correctly (8 kHz, 20 ms, base64) | Measures mouth-to-ear round-trip and reports P50/P95 |
| STT/LLM/TTS wiring | 15 % | Streaming STT, streaming LLM, streaming TTS; back-pressure handled | Partial-transcript consumption; graceful degradation on upstream errors |
| Barge-in | 10 % | Working: user can interrupt TTS and the agent responds | Exposes a configurable grace period; distinguishes backchannel from barge-in (see mod-106 ex-04) |
| DTMF | 5 % | Keypad presses reach the handler | Inband DTMF + RFC 4733 both handled |
| Security | 10 % | `X-Twilio-Signature` validated; secrets not in-git; WSS only | Credentials rotated; rate-limit on `/voice` webhook; replay-attack guard |
| Observability | 5 % | Call-SID in every log line | Twilio event timeline correlated with internal spans |
| Shutdown | 5 % | Call ends cleanly; TTS flushes; WS closes on `BYE` | Final `end` or `handoff` message sent on both surfaces |

Below 70 % is a fail-and-redo. The most common sub-70 failure is a Media Streams agent that works on the sunny path but drops the ball on barge-in or on µ-law resampling (the TTS plays fast/slow/chipmunky because the sample rate is wrong).

## 5. Common mistakes

- **µ-law vs linear PCM confusion.** Media Streams carries µ-law at 8 kHz. If your STT expects linear 16 kHz PCM, you must resample on your side. The audio-engineering bugs here manifest as the STT transcribing gibberish — the frames arrived, they just don't match the expected format.
- **Sending WAV headers in outbound frames.** Twilio expects raw µ-law bytes, base64-encoded. A WAV header makes the first second of audio sound like static.
- **Forgetting `streamSid` on outbound media messages.** Twilio requires `streamSid` on every `media` event you send. Missing it is a silent no-op.
- **Not handling `<Start>` vs `<Connect>` correctly.** `<Start><Stream>` is a *fork*; the rest of the TwiML keeps running. `<Connect><Stream>` *transfers control* to the stream; downstream TwiML runs only after the WS closes. Picking the wrong one explains "my agent plays greeting then hangs up" vs "my agent duplicates audio."
- **Treating `prompt` messages as streaming.** ConversationRelay `prompt` messages are complete-utterance (final) by default; partial transcripts arrive separately. Reply only on `last: true`.
- **Not validating webhook signatures.** Open your webhook to the internet without `X-Twilio-Signature` validation and it will eventually be crawled.
- **Secrets in the TwiML.** TwiML is served over HTTPS, but it's still printed to logs. Put account SIDs and auth tokens in server-side env vars only.
- **Barge-in without canceling the LLM stream.** If the user speaks over the TTS and you keep generating tokens, Twilio drops the audio but you're wasting LLM tokens *and* the "previous assistant turn" in your history is a reply the user never fully heard — your conversation state is now wrong.
- **One-way audio from bad `track=`.** `<Stream track="inbound_track">` gives you only the caller's audio; `track="both_tracks"` gives you both legs on separate `track` values in each media event. Pick deliberately.
- **No max-duration cap.** A `<Connect><Stream>` with a dead handler can hold a Twilio call indefinitely. Always set a server-side timeout.
- **Testing only on the local tunnel.** Twilio's actual edge pathes audio across continents. P95 latency on `ngrok` is misleading; test with the tunnel in your production region before claiming latency numbers.
- **Mixing up the two surfaces' message schemas.** `prompt` + `text` are CR; `media` + `mark` + `clear` are Media Streams. The two WebSockets speak different JSON.

## 6. References

Primary — Twilio documentation:

- Twilio Voice TwiML — `https://www.twilio.com/docs/voice/twiml`
- TwiML `<Stream>` (Media Streams) — `https://www.twilio.com/docs/voice/twiml/stream`
- Media Streams WebSocket protocol — `https://www.twilio.com/docs/voice/media-streams/websocket-messages`
- TwiML `<ConversationRelay>` — `https://www.twilio.com/docs/voice/twiml/connect/conversationrelay`
- ConversationRelay WebSocket messages — `https://www.twilio.com/docs/voice/twiml/connect/conversationrelay/messages`
- Webhook security (`X-Twilio-Signature`) — `https://www.twilio.com/docs/usage/webhooks/webhooks-security`
- Twilio call-progress events — `https://www.twilio.com/docs/voice/twiml#request-parameters`
- Twilio console (call logs, debugger) — `https://console.twilio.com/`

Primary — standards:

- RFC 3261 — SIP — `https://datatracker.ietf.org/doc/html/rfc3261` (what Twilio speaks over its SIP trunks)
- RFC 8866 — SDP — `https://datatracker.ietf.org/doc/html/rfc8866`
- RFC 3550 — RTP — `https://datatracker.ietf.org/doc/html/rfc3550`
- RFC 4733 — DTMF over RTP — `https://datatracker.ietf.org/doc/html/rfc4733`
- ITU-T G.711 — Pulse code modulation of voice frequencies — `https://www.itu.int/rec/T-REC-G.711/en` (the µ-law/A-law codec Twilio speaks)
- RFC 6455 — The WebSocket Protocol — `https://datatracker.ietf.org/doc/html/rfc6455`

Standards / policy anchors referenced indirectly (used by review when the agent touches regulated audio):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source policy note. TwiML verbs and ConversationRelay JSON schemas evolve; all event names and parameter names in this reference carry `<!-- verify-at-runtime: ... -->` and must be re-pulled from Twilio's docs on first use. The ConversationRelay provider list (Deepgram, Amazon, ElevenLabs, OpenAI) is also moving — Twilio adds and removes providers between quarterly releases.
