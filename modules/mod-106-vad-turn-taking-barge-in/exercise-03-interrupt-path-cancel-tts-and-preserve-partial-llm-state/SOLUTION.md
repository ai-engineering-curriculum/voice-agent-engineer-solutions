# exercise-03 — Interrupt Path: Cancel TTS and Preserve Partial LLM State — Reference Solution

## 1. Solution overview

Barge-in is the moment a user talks over the agent's voice. Handled well, the agent stops within ~ 200 ms and the conversation feels real-time. Handled badly, three distinct bugs appear:

- **Keep-talking bug**: the agent keeps emitting audio after the user started — the single most-hated voice-UX failure.
- **Ghost-answer bug**: the agent silently remembers it said a full paragraph even though the user only heard half, so its next turn makes no sense ("as I was saying, step 4…").
- **Stuck-in-cancel bug**: the agent cancels so aggressively that transient noises cancel it; it ends up silent, or it double-cancels and loses conversational state.

This exercise builds the interrupt path as a single pipeline-level operation that is **atomic in effect**: when the user starts a turn, the agent's TTS stops within the audible threshold, the conversation history is trimmed to the part the user actually heard, and the LLM generation that was producing those tokens is cancelled cleanly.

Deliverables of the solution:

- A labelled map of state that the interrupt must touch: LLM stream, TTS stream, audio playback buffer, conversation history, telemetry.
- A canonical **truncation algorithm** that maps "how much audio did the user hear" to "where should I cut the assistant text."
- A reference event handler (framework-agnostic; shown against the OpenAI Realtime protocol as the concrete target).
- Correctness invariants (what has to be true after the interrupt completes) and the common race-condition failures.
- A test plan that exercises each failure mode.

Latencies and durations here are **illustrative starting values** unless they are cited to a public spec (e.g., the OpenAI Realtime event names).

## 2. Implementation

### 2.1 What state is in flight — and must be touched

At the moment a user starts a new turn mid-TTS, the pipeline is holding five live things:

| State | Who owns it | What "cancel" means for it |
|---|---|---|
| **LLM generation stream** | LLM provider (streaming decode) | Send a cancel to the provider; stop pulling deltas; drop any delta that arrives after the cancel. |
| **TTS synthesis stream** | TTS provider or local model | Send a cancel; drop any audio chunk that arrives after the cancel. |
| **Audio playback buffer** | Local audio sink (WebRTC / OS audio) | **Flush immediately.** This is the only step the user physically perceives. Everything else is bookkeeping. |
| **Conversation history (assistant partial)** | Agent orchestrator | Truncate the assistant message to the word/char/token that corresponds to the last audio sample the user actually heard. |
| **Telemetry / logs** | Observability layer | Record: when user spoke-started, when cancel fired, how many audio ms were truncated, what the final truncated assistant text was. |

The important order:

1. **Flush the audio sink first**, synchronously. Users hear silence immediately.
2. **Cancel the TTS stream.** It may keep emitting a few chunks that are now discarded.
3. **Cancel the LLM stream** (if the response is still streaming).
4. **Truncate the assistant message in conversation state** to the audible prefix.
5. **Emit telemetry.**

If you reverse 1 and 2, the user keeps hearing audio for the duration of the TTS-cancel round-trip. That is the "keep-talking bug" and it is what users remember.

### 2.2 The truncation algorithm

The conversation-state truncation is the subtlest part. The LLM may have already produced 400 tokens worth of assistant text, but the TTS only converted 120 tokens of that into audio, and the user only *heard* the first 80 tokens' worth before interrupting. The assistant's conversation entry must become the text that corresponds to those 80 tokens — not the 400 the LLM produced, not even the 120 the TTS synthesised.

The mapping chain to maintain:

```
assistant_text_tokens[]  →  tts_chunks[]  →  audio_samples[]  →  played_audio_samples
         │                       │                 │                     │
         │                       │                 │                     └── known at interrupt time
         │                       │                 │                        (= playback_position_ms when flush fires)
         │                       │                 │
         │                       │                 └── per-chunk duration metadata from TTS
         │                       │
         │                       └── per-chunk text span metadata from TTS (which text produced this chunk)
         │
         └── running index, one entry per LLM token streamed in
```

Truncation:

1. At flush, read `played_audio_samples_ms` from the audio sink. This is the ground truth of "what the user heard."
2. Walk `tts_chunks[]` summing their durations until the cumulative duration ≥ `played_audio_samples_ms`. That gives you the last **audible TTS chunk index**.
3. Each TTS chunk has a text span `[start_char, end_char)` in the assistant message. Take the `end_char` of the last audible chunk — that is your truncation point.
4. Set `assistant_message.content = assistant_text[:end_char]`.
5. Append an orchestrator-side note to the log (not the message) recording what was truncated.

A reference shape of the per-chunk metadata you need to carry (framework-agnostic):

```python
@dataclass
class TTSChunk:
    chunk_index: int
    audio_duration_ms: int        # exact duration of the synthesised audio
    text_span: tuple[int, int]    # (start_char, end_char) in the assistant message
    audio_bytes_or_url: ...       # the actual payload (opaque here)
```

OpenAI Realtime provides a protocol-level analogue of this: the `conversation.item.truncate` client event takes `item_id`, `content_index`, and `audio_end_ms` (inclusive duration in ms), and the server trims the assistant message on the server side. See the [OpenAI Realtime client-events reference](https://developers.openai.com/api/reference/resources/realtime/client-events) for the current event shape.

Edge cases to handle explicitly:

- **Interrupt before the first audible chunk**: `played_audio_samples_ms = 0`. Truncate to empty string. The assistant message either becomes an empty entry or is dropped entirely (orchestrator policy).
- **Interrupt after TTS is complete** (user starts talking during the silent tail): the user heard the whole message. Do not truncate; just end the current turn and advance to the next user turn.
- **Interrupt during a tool call / function call segment**: if the assistant was in the middle of calling a tool (no audio to flush), you still cancel the LLM, but there is nothing for the user to have "heard." Record the partial tool call as cancelled; do not append it to history as if it had executed.
- **TTS chunks that cross character boundaries** (e.g., a chunk ends mid-word because the TTS batched a phoneme): snap truncation to the next whitespace boundary, not mid-word. Mid-word truncation surfaces in the next LLM turn as garbled context.

### 2.3 Reference event handler (OpenAI Realtime shape)

OpenAI Realtime is the concrete protocol this exercise uses as a worked example because the server exposes the invariants explicitly.

Relevant events (per `https://platform.openai.com/docs/guides/realtime`; names verified at the time of writing but re-check the current docs):

- Client → server: `input_audio_buffer.append` (user audio frames in).
- Server → client: `input_audio_buffer.speech_started` (server VAD fired).
- Client → server: `response.cancel` (stop the assistant's current response generation).
- Client → server: `conversation.item.truncate` (trim the assistant item to `audio_end_ms`).
- Server → client: `response.audio.delta` (assistant audio chunks — may still arrive briefly after `response.cancel` due to pipelining).
- Server → client: `response.audio.done` and `response.done` (natural end).

Reference handler (pseudo-Python, framework-agnostic):

```python
async def on_user_speech_started(event):
    # 1. Flush audio sink immediately. Nothing else matters until this runs.
    audio_sink.flush()

    # 2. Cancel in-flight response (LLM + TTS on the server side).
    await ws.send_json({"type": "response.cancel"})

    # 3. Compute the truncation point from local playback bookkeeping.
    played_ms = audio_sink.played_ms_since(last_response_started_at)
    item_id, audible_end_ms = find_last_audible_item_and_offset(played_ms)

    # 4. Instruct the server to trim its copy of the assistant message.
    if item_id is not None:
        await ws.send_json({
            "type": "conversation.item.truncate",
            "item_id": item_id,
            "content_index": 0,
            "audio_end_ms": audible_end_ms,
        })

    # 5. Drop any further response.audio.delta / response.audio_transcript.delta
    #    events that arrive for this cancelled response_id.
    interrupted_response_ids.add(current_response_id)

    # 6. Telemetry.
    log({
        "event": "barge_in",
        "response_id": current_response_id,
        "played_ms": played_ms,
        "truncated_to_ms": audible_end_ms,
        "latency_ms": now() - event["server_event_time_ms"],
    })
```

Safety nets this handler encodes:

- The `interrupted_response_ids` set guards against late-arriving deltas corrupting playback.
- The explicit `played_ms_since(last_response_started_at)` call keeps the truncation grounded in audio actually played by *this* response, not aggregated across prior responses.
- Telemetry is emitted at the end so it does not race the flush.

### 2.4 Correctness invariants

After a barge-in handler runs, the following must hold. Each is a test case.

| Invariant | Test |
|---|---|
| `audio_sink.is_flushed() == True` within 50 ms of `speech_started`. | Timed test; probe the sink. |
| Conversation history's last assistant message text ≈ transcript of what the user heard (modulo TTS word-boundary snapping). | Compare `assistant_message.content` to a human-labelled "audible-prefix" on a recorded barge-in. |
| No audio playback occurs more than 100 ms after flush (late deltas must be dropped). | Instrument the sink to count samples played after flush. |
| LLM / TTS provider receives a cancel for the current response_id. | Mock provider test; assert `response.cancel` was sent. |
| A second `speech_started` during the cancel-in-flight window does **not** re-fire cancel. | Replay two VAD events spaced 50 ms apart; assert only one cancel sent. |
| If the user's new audio turns out to be a non-speech noise (false-trigger), the agent's **next** turn is coherent — either continues from the truncated point or restates. The system must not leave the LLM in a half-cancelled state. | Record a false-trigger barge-in and audit the next turn. |

### 2.5 Race-condition failure modes

Barge-in is where every race condition in the pipeline surfaces at once. The canonical ones:

| Symptom | Root cause | Fix |
|---|---|---|
| User hears a half-second of audio *after* saying "wait, stop." | Audio sink wasn't flushed synchronously; flush was awaited after a cancel round-trip. | Flush first, synchronously. Everything else is async. |
| Assistant's next turn starts with text the user never heard. | Truncation used `tts_chunks_sent` or `llm_tokens_streamed` instead of `played_audio_samples_ms`. | The only authoritative counter is the playback sink. |
| Multiple spurious barge-ins fire for one actual interrupt. | VAD jitter produced several `speech_started` events; handler fired per event. | Debounce: once a cancel fires, ignore further `speech_started` until the next response starts or a cooldown elapses. |
| Agent locks up and stops generating entirely. | Cancel was sent, but the next-user-turn handler also cleared a flag the generation loop was waiting on. | Separate "cancel current response" from "end conversation." They are different operations. |
| `conversation.item.truncate` points to an `item_id` that no longer exists (server already closed it). | Race between `response.done` arriving and the client sending `truncate`. | On `response.done`, record the response as closed; skip the truncate step; still emit the barge-in telemetry so the dashboard shows it happened. |
| Assistant history diverges between client and server (client thinks it's truncated, server has the full version). | Client truncated locally but didn't send `conversation.item.truncate` to the server. | The two operations must be paired. If either fails, log a reconciliation event; the server copy is authoritative for the next turn. |
| Audio chunks keep arriving for a cancelled response. | `response.cancel` is not instantaneous; chunks already in the pipe still deliver. | Track `cancelled_response_ids`; drop deltas whose `response_id` is in the set. |

### 2.6 Where the exercise sits in the broader pipeline

Barge-in correctness depends on:

- A VAD that fires `speech_started` early and correctly (exercise-01). Over-aggressive VAD → spurious barge-ins; under-aggressive → delayed cancel.
- A semantic EoU gate (exercise-02) that keeps the system from thinking the user finished when they paused mid-interrupt.
- A backchannel-vs-turn-grab classifier (exercise-04) that determines whether a short "mm-hm" should even trigger the interrupt path. Not every user vocalisation is a barge-in.
- A metric suite (exercise-05) that aggregates barge-in latency, truncation accuracy, and false-trigger-cancel rates into a dashboard.

Run the barge-in path in isolation first, then layer the gates in front of it. Reversing that order makes it impossible to tell which layer is responsible for any given bug.

## 3. Validation steps

A finished submission should pass each check.

1. **Five-state map present.** LLM stream, TTS stream, audio sink, conversation history, telemetry all enumerated as state the interrupt touches.
2. **Order of operations explicit.** Flush audio first (synchronously), then cancel LLM/TTS, then truncate, then telemetry — in that order, with rationale.
3. **Truncation algorithm specified.** The audio → text mapping walks from `played_audio_samples_ms` through `tts_chunks[]` to a character offset in the assistant message.
4. **Edge cases covered.** Zero-audio-played, interrupt-after-TTS-done, interrupt-during-tool-call, mid-word truncation are each handled.
5. **Reference handler present.** A framework-agnostic or Realtime-API-shaped handler implements the five steps; event names and parameters are consistent with current docs or marked unverified.
6. **Invariants listed.** At least four of the six invariants in §2.4 are explicit, with a test matching each.
7. **Race conditions addressed.** At least four of the seven race-condition rows in §2.5 are called out with a fix.
8. **Interaction with sibling exercises.** The submission acknowledges that VAD (ex-01), EoU (ex-02), and backchannel (ex-04) sit upstream.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| State map | 15 % | Five states enumerated with "what cancel means" | Per-state ownership diagram (who holds the authoritative copy) |
| Ordering | 15 % | Flush-first discipline justified | Explicit latency-budget per step summing to a user-perceived threshold |
| Truncation algorithm | 20 % | `played_ms → chunk → text_span → char_offset` chain present | Word-boundary snapping; empty-message case handled; server-authoritative reconciliation |
| Reference handler | 15 % | Working pseudo-code with the five steps, cancelled-response-id set | Debounce logic; tool-call-in-flight branch |
| Invariants + tests | 15 % | ≥ 4 invariants with test shapes | Timed assertions on the 50 ms / 100 ms boundaries |
| Race conditions | 15 % | ≥ 4 of the seven rows named with fixes | Includes the "client/server state divergence" case |
| Pipeline framing | 5 % | Acknowledges VAD / EoU / backchannel upstream | Explicit "run barge-in in isolation first" testing discipline |

Scoring < 70 % is a fail-and-redo. The most common sub-70 failure is truncating on LLM-token count or TTS-chunk count instead of on played-audio-ms, which means the assistant's next turn references text the user never heard.

## 5. Common mistakes

- **Cancelling before flushing.** The TTS-cancel round-trip is tens of ms; during that time, the audio sink keeps playing. Users remember this specifically.
- **Truncating on LLM tokens, not played audio.** The LLM finished a 400-token generation; the user heard 80. Truncating to the 400 corrupts all future turns.
- **Using `response.cancel` without `conversation.item.truncate`.** Cancel stops *future* generation; truncate trims *past* state. You need both. (Per the Realtime API semantics — see `https://platform.openai.com/docs/guides/realtime`.)
- **Not debouncing `speech_started`.** VAD jitter fires two events 30 ms apart; naive handler double-cancels and corrupts state.
- **Dropping deltas with the wrong `response_id`.** Late deltas from the cancelled response play audio you thought you cancelled. Track the set of cancelled response_ids explicitly.
- **Treating a tool-call-in-flight barge-in like an audio barge-in.** There's no audio to flush; cancelling mid-tool-call needs its own handling so the tool-call history doesn't become inconsistent.
- **Mid-word truncation.** `assistant.content = "I'd like to help with your ac"` is both ugly in logs and dangerous for the next LLM turn. Snap to whitespace.
- **No reconciliation when `truncate` fails.** The server eventually tells you the item was already closed; don't crash — reconcile and log.
- **Barge-in metrics absent from telemetry.** If you can't grep for `event=barge_in`, you can't tune the policy. Log every barge-in with the three numbers: `played_ms`, `truncated_to_ms`, `latency_ms`.
- **Thinking barge-in is a VAD-only problem.** The VAD fires; the *path* is what matters. Correct-firing VAD into a broken cancel path is the worst UX, because the agent knows the user is talking and still keeps talking.

## 6. References

Primary — the concrete realtime protocol used in the worked example:

- OpenAI Realtime API (events including `response.cancel`, `conversation.item.truncate`, `input_audio_buffer.speech_started`) — `https://platform.openai.com/docs/guides/realtime`
- Google Gemini Live (analogous barge-in surface) — `https://ai.google.dev/gemini-api/docs/live`
- LiveKit Agents (production framework that bundles VAD + barge-in path) — `https://github.com/livekit/agents`
- Pipecat framework — `https://github.com/pipecat-ai/pipecat`

Supporting — audio playback and WebRTC flush semantics:

- WebRTC audio-engine reference — `https://webrtc.googlesource.com/src`
- WebAudio API `AudioBufferSourceNode` cancellation semantics — `https://developer.mozilla.org/docs/Web/API/AudioBufferSourceNode`

Related exercises:

- exercise-01 (Silero VAD tuning) — upstream; false-trigger rate there bounds spurious-barge-in rate here.
- exercise-02 (semantic EoU) — gates the "but is the user really starting a turn" question that this handler assumes.
- exercise-04 (backchannel vs turn-grab) — determines whether the interrupt path should fire at all for a given short vocalisation.
- exercise-05 (turn-taking metric suite) — aggregates the per-barge-in telemetry this exercise emits into a dashboard.

Standards referenced indirectly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework` — `MANAGE` function: interrupt-path correctness is a mitigation for the user-harm risk of "AI keeps talking over the user"; log the mitigation and its measured latency.
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/` — barge-in is a surface for denial-of-service-style attacks (adversarial audio that forces frequent false barge-ins). Treat the path as attack-surface.
- MITRE ATLAS — `https://atlas.mitre.org/` — audio-adversarial threat-model reference; forced-barge-in belongs in the evasion category.

Source policy note. Event names and parameters for the OpenAI Realtime API (`response.cancel`, `conversation.item.truncate`, `audio_end_ms`) are quoted against the current public docs and should be re-verified on each release. Latency targets (50 ms audio-flush, 200 ms perceived barge-in) are illustrative; the production numbers are the ones measured by the metric suite in exercise-05.
