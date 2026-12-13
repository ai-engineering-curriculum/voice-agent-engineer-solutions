# exercise-03 — Streaming Graph with TTS Start on First LLM Token — Reference Solution

## 1. Solution overview

The single biggest free win in a voice-agent budget is **overlapping LLM generation with TTS synthesis** so that the user hears the start of the reply while the LLM is still producing the rest of it. The naive serial pipeline pays `TTFT + TOTAL_LLM_TIME + TTS_TOTAL` on the critical path. The streaming graph pays `TTFT + FIRST_SENTENCE_TTS_TFB + SPEAK_UNTIL_NEXT_CHUNK_READY`. On realistic workloads that's 300–700 ms saved from the mouth-to-mouth budget defined in exercise-01.

The graph has three non-obvious moving parts:

1. **Chunking.** When to flush the current text buffer to TTS. Flush too early and intonation is wrong; flush too late and the user hears dead air.
2. **Backpressure.** The audio output clock runs at ~16 kHz (TTS) or 48 kHz (WebRTC). The LLM produces tokens on its own schedule. If TTS consumes faster than the LLM produces, you under-run and get a gap; if the LLM produces faster than TTS consumes, the queue grows and interrupt latency balloons.
3. **Barge-in.** The caller interrupts. The pipeline has to cancel in-flight TTS, truncate the LLM, roll back the "assistant said …" context so the LLM doesn't later claim it said something the user never heard. Mod-106 ex-03 covers barge-in mechanics; this exercise covers the graph plumbing that makes them cheap.

The deliverable is a runnable async streaming skeleton that demonstrates:

- Token-by-token LLM streaming consumed by a sentence/clause-boundary splitter.
- Streaming TTS kicked off on the first speakable chunk, with subsequent chunks appended.
- A single audio output queue with explicit backpressure.
- A barge-in signal that cancels the TTS and truncates the assistant message.
- OTEL events (from exercise-02) at every anchor point.

<!-- verify-at-runtime: Vendor SDK streaming APIs (OpenAI, Anthropic, ElevenLabs, Cartesia, Deepgram) each have their own iterator shapes. The skeleton below uses abstract async iterators; wire vendor adapters at the boundary. Re-check SDK docs before copy-paste. -->

## 2. Implementation

### 2.1 The graph

```
           LLM stream (tokens)
                 │
                 ▼
           ┌──────────┐
           │ splitter │  flush when: punctuation + ≥ N chars, OR end-of-stream
           └─────┬────┘
                 │ speakable chunks
                 ▼
           ┌──────────┐
           │ tts.send │  streaming request to vendor; one call per chunk
           └─────┬────┘
                 │ audio bytes
                 ▼
           ┌──────────┐
           │  output  │  bounded queue; drained by transport (WebRTC/PSTN)
           │  queue   │
           └─────┬────┘
                 │ pcm/opus frames
                 ▼
            transport
                 │
           ◀─────┴────── barge-in signal (from VAD)
                 │
           cancel all three stages + truncate assistant turn
```

Key invariants:

- **One producer, one consumer per edge.** No cross-talk. Each stage has exactly one `asyncio.Queue` (or equivalent) feeding the next.
- **Bounded queues everywhere.** Unbounded queues hide bugs and make barge-in slow. The audio queue in particular should hold **no more than ~200 ms of audio** (10 × 20 ms frames at WebRTC packet times).
- **Cancellation propagates upstream.** When the user barges in, the audio queue is drained *synchronously*, then the TTS task is cancelled, then the LLM iterator is `aclose()`-d. In that order.

### 2.2 Sentence/clause splitter

The splitter is the one piece most teams get wrong. The canonical rule:

- Maintain a running buffer of LLM tokens.
- Flush the buffer when it ends in **a sentence-terminating punctuation (`.`, `!`, `?`)** *and* has at least ~80 characters, OR when it ends in a clause punctuation (`,`, `;`, `:`) *and* has at least ~140 characters, OR when the LLM stream ends.
- On the *very first* flush, drop the character threshold by ~50% so the first audible speech is as early as possible — the user tolerates slightly worse intonation on the opening word much more than they tolerate dead air.

```python
import re
from dataclasses import dataclass

SENTENCE_END = set(".!?")
CLAUSE_END = set(",;:")

@dataclass
class SplitterConfig:
    first_chunk_min_chars: int = 40
    sentence_min_chars: int = 80
    clause_min_chars: int = 140
    hard_max_chars: int = 300    # emergency flush — never buffer more than this

async def chunker(tokens, cfg: SplitterConfig = SplitterConfig()):
    buf = []
    first = True
    async for tok in tokens:
        buf.append(tok)
        s = "".join(buf)
        last = s[-1] if s else ""
        if len(s) >= cfg.hard_max_chars:
            yield s; buf.clear(); first = False
            continue
        min_chars = cfg.first_chunk_min_chars if first else cfg.sentence_min_chars
        if last in SENTENCE_END and len(s) >= min_chars:
            yield s; buf.clear(); first = False
            continue
        min_chars_clause = cfg.first_chunk_min_chars if first else cfg.clause_min_chars
        if last in CLAUSE_END and len(s) >= min_chars_clause:
            yield s; buf.clear(); first = False
            continue
    if buf:
        yield "".join(buf)
```

Rationale for the parameters:

- **80-char sentence threshold.** Below this the TTS doesn't have enough prosodic context and the chunk sounds clipped. Above this you're adding latency for no benefit.
- **140-char clause threshold.** Clause-boundary flushes are a tool of last resort for long sentences. They sound slightly worse than sentence-boundary flushes, so hold off unless the sentence is dragging.
- **First-chunk override.** First audible speech latency dominates user perception. Trade intonation for speed on the first chunk, nowhere else.
- **Hard max.** Guarantees the user never waits > `hard_max` tokens for the first flush, even if the LLM is pathologically punctuation-free.

### 2.3 TTS task — one streaming call per chunk

```python
import asyncio

AUDIO_QUEUE_MAX_FRAMES = 10   # ~200 ms at 20 ms frames

class TtsPipeline:
    def __init__(self, tts_client):
        self.tts = tts_client
        self.audio_q: asyncio.Queue[bytes] = asyncio.Queue(AUDIO_QUEUE_MAX_FRAMES)
        self._task: asyncio.Task | None = None
        self._cancel_event = asyncio.Event()

    async def run(self, text_chunks):
        """Consume speakable chunks and push audio frames to self.audio_q."""
        try:
            async for chunk in text_chunks:
                if self._cancel_event.is_set():
                    break
                await self._synthesize_chunk(chunk)
        finally:
            await self.audio_q.put(b"")  # EOS sentinel

    async def _synthesize_chunk(self, text):
        stream = await self.tts.stream(text=text, format="pcm_16000")
        async for frame in stream:
            if self._cancel_event.is_set():
                await stream.aclose()
                return
            await self.audio_q.put(frame)   # backpressure here is the whole point

    def cancel(self):
        self._cancel_event.set()
        # Drain the queue so transport stops sending audio ASAP.
        while not self.audio_q.empty():
            try: self.audio_q.get_nowait()
            except asyncio.QueueEmpty: break
```

Three points:

- **`asyncio.Queue(maxsize=N)` is the backpressure.** `await audio_q.put(frame)` blocks when the queue is full, which pauses TTS synthesis, which (when TTS pauses) pauses the upstream chunk feed. The LLM is not paused, but the LLM stream is bounded by its own vendor rate limits anyway.
- **Drain *then* cancel.** On barge-in, drain the already-produced audio so the transport sends silence immediately; then set the cancel event so the TTS task exits. Reverse this order and the transport keeps sending for 200 ms after the user barges in.
- **One streaming TTS call per chunk.** Opening new streams has a cost (TLS handshake amortized by HTTP/2, but still ~20–50 ms); consider the alternative of **one long-lived stream that accepts appended text** if your TTS vendor supports it (Cartesia and ElevenLabs do; others require per-request streams). The per-chunk pattern is the baseline; per-stream appends are a stretch optimization.

### 2.4 LLM task — text in, tokens out, with barge-in

```python
class LlmPipeline:
    def __init__(self, llm_client):
        self.llm = llm_client
        self._iter = None

    async def generate(self, messages):
        # Kept as an async iterator so chunker() can consume it.
        self._iter = self.llm.stream(messages=messages, stream=True)
        try:
            async for ev in self._iter:
                if ev.type == "content.delta":
                    yield ev.delta
        finally:
            if self._iter is not None:
                await self._iter.aclose()

    async def cancel(self):
        if self._iter is not None:
            await self._iter.aclose()
```

Important: on barge-in, the assistant's reply is **truncated at the last token the user actually heard**, not at the last token the LLM produced. The orchestrator has to track "what did we actually play" (a byte count from the audio queue + a byte-per-token mapping from TTS, or more practically the `text_so_far` committed to TTS when the barge-in event fired). Full details live in mod-106 ex-03; here the key is that the LLM task must be cancellable mid-stream.

### 2.5 Orchestrator — wiring the graph

```python
from opentelemetry import trace
tracer = trace.get_tracer("voice.turn")

async def run_turn(call_id, turn_idx, user_text, llm_pipeline, tts_pipeline, transport):
    with tracer.start_as_current_span("call.turn") as root:
        root.set_attribute("voice.call.id", call_id)
        root.set_attribute("voice.turn.index", turn_idx)

        tts_pipeline._cancel_event = asyncio.Event()

        # 1. LLM stream
        llm_tokens = llm_pipeline.generate([
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": user_text},
        ])

        # 2. Chunker
        chunks = chunker(llm_tokens)

        # 3. TTS task
        tts_task = asyncio.create_task(tts_pipeline.run(chunks))

        # 4. Transport drain
        transport_task = asyncio.create_task(drain(tts_pipeline.audio_q, transport, root))

        # 5. Barge-in listener
        bargein_task = asyncio.create_task(wait_for_bargein(transport, root))

        done, pending = await asyncio.wait(
            {tts_task, transport_task, bargein_task},
            return_when=asyncio.FIRST_COMPLETED,
        )
        if bargein_task in done and bargein_task.result():
            root.add_event("voice.bargein")
            tts_pipeline.cancel()
            await llm_pipeline.cancel()
            # Truncate the assistant turn to what was actually played.
            spoken = await tts_pipeline.spoken_text()
            root.set_attribute("voice.turn.truncated_at_chars", len(spoken))

        for t in pending:
            t.cancel()

async def drain(audio_q, transport, root):
    first = True
    while True:
        frame = await audio_q.get()
        if frame == b"": return
        if first:
            root.add_event("tts.first_audio")
            first = False
        await transport.send(frame)
```

### 2.6 Where the OTEL events plug in

To confirm the graph is actually streaming:

| Span / event | When to emit | Why |
|---|---|---|
| `llm.generate` span start | LLM stream begins | Anchor for TTFT |
| `llm.first_token` event | First non-empty token delta | Measures LLM TTFT |
| `tts.synthesize` span start | First call to `tts.stream(...)` | Anchor for TTS TTFB |
| `tts.first_audio` event | First frame off the audio queue | Measures TTS TTFB |
| `voice.bargein` event | Barge-in detected | Truncation evidence |
| `playback.first_frame` event (client) | `<audio>` playing fires | True mouth-to-mouth |

The overlap metric (exercise-02 §2.7): `tts.first_audio_ts - llm.first_token_ts`. If this is roughly equal to "first-chunk TTS TTFB" the graph is streaming correctly. If it's roughly equal to "full LLM time + full TTS time," the graph is still serial and the splitter is misconfigured.

### 2.7 Benchmarking the win

On a representative turn (90-token reply, GPT-4-class streaming LLM at ~40 tokens/sec, mainstream streaming TTS at TTFB ≈ 180 ms, PCM 16 kHz output):

| Pipeline | p50 mouth-to-mouth (server-side) | Notes |
|---|---:|---|
| Serial (wait for LLM, then full-text TTS) | ~ 1 700 ms | LLM total ≈ 2 250 ms? No — 90 tok / 40 tps ≈ 2.25 s; add TTS 400 ms; wins because LLM finishes faster if shorter |
| Full-text TTS after LLM done | ~ 2 650 ms | 90 tok / 40 tps = 2.25 s + TTS_TOTAL 400 ms |
| Chunked TTS (sentence boundary) | ~ 800 ms | LLM TTFT 230 ms + first sentence (~20 tok / 40 tps = 500 ms) + TTS TTFB 180 ms ≈ 910 ms; overlap shaves a bit more |
| Chunked TTS + first-chunk aggressive | ~ 620 ms | first-chunk threshold 40 chars ⇒ ~12 tok / 40 tps = 300 ms; +TTS TTFB 180 ms ≈ 480 ms |

These numbers are not a benchmark result; they are a sanity model. Re-measure with the exercise-02 harness in your own stack. The *shape* is what matters: chunked streaming earns a factor of two over naive serial, and aggressive first-chunk earns another ~30%.

### 2.8 Gotchas specific to voice

- **Mid-token punctuation.** LLM stream chunks don't align to characters; a token may be `" .\n"`. Check the *concatenated* buffer for terminators, not the incoming token.
- **Code blocks, URLs, numbers.** `3.14` is not a sentence boundary. Suppress flushes when `.` followed by a space is preceded by a digit on both sides. Suppress when the running buffer ends in `http://` or `www.`.
- **Abbreviations.** `Mr.`, `Dr.`, `vs.`, `etc.` — a short allow-list is enough; bail out on punctuation-only buffers shorter than 2 words.
- **Non-English punctuation.** `。` `！` `？` `、` for CJK; keep them in your terminator set.
- **TTS stripping punctuation.** Some vendors drop the terminating punctuation from the synthesized audio because they treat it as metadata. If your chunk ends in `.` and the next chunk begins with a leading space then `The …`, you may hear "…reply The reply…" — that leading space is important. Keep it in the next chunk.
- **Audio format mismatch.** TTS delivers 16 kHz PCM; transport wants 48 kHz Opus. The resample + encode step adds 2–5 ms per frame and must be in the drain task, not the TTS task, or it blocks synthesis.
- **Reconnection.** If TTS WebSocket drops mid-chunk, you must re-synthesize *from the next chunk*, not from the start. The audio queue is append-only; the chunk index is the resume point.

## 3. Validation steps

1. **Run the skeleton end-to-end** against a mock TTS that emits 20 ms frames at wall-clock 20 ms. The first frame should arrive at the transport ≤ (LLM TTFT + first-chunk LLM time + TTS TTFB).
2. **Measure the overlap metric.** `tts.first_audio - llm.first_token` should be ≤ first-chunk-TTS-TTFB + ~50 ms. If it's close to `TOTAL_LLM`, the chunker didn't flush early.
3. **Verify backpressure.** Lower `AUDIO_QUEUE_MAX_FRAMES` to 2 and confirm synthesis pauses as expected (queue stays full; TTS throughput matches transport draining).
4. **Test barge-in.** Inject a barge-in event 300 ms after `tts.first_audio`. The transport should go silent within ≤ 50 ms; the LLM span should end with `voice.bargein` event; the assistant message in the history should be truncated.
5. **Test abbreviation handling.** Feed `"Dr. Smith said 3.14 is pi. That's Mr. Pi's number."` as mocked tokens. The chunker should not flush after `Dr.`, `Mr.`, or `3.14`.
6. **Test a URL.** `"Visit https://example.com. Then continue."` — chunker should not flush mid-URL.
7. **Load test with 50 concurrent turns.** The `tts.first_audio` p95 should move by < 20% versus a single-call baseline. If it moves more, you're vendor-rate-limited and need to parallelize or queue.
8. **Reconnection drill.** Kill the TTS WebSocket mid-utterance; the pipeline should re-stream from the next chunk, not from the start, with at most a single-chunk duration gap.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Graph shape | 10 % | One producer / one consumer per edge; audio queue bounded | Explicit state diagram in the README |
| Chunker policy | 15 % | Sentence + clause thresholds; first-chunk override | Abbreviation / URL / number guards |
| TTS streaming | 15 % | Streaming request per chunk; bytes flow through bounded queue | Long-lived TTS stream variant for vendors that support it |
| Backpressure | 10 % | Bounded audio queue blocks synthesis | Measured under-run / over-run counts |
| Barge-in | 15 % | Cancels TTS, drains queue, truncates LLM, trims assistant turn | ≤ 50 ms end-to-end interrupt time |
| OTEL events | 10 % | `llm.first_token`, `tts.first_audio`, `voice.bargein` present | Overlap metric panel wired |
| Benchmark evidence | 15 % | Measured win over serial baseline reported | Includes p50 and p95; cold vs warm |
| Robustness | 10 % | Abbreviation, URL, number cases handled; reconnect drill passes | CJK punctuation set; multi-language regression tests |

Below 70 % is a rewrite. Most common failure: the splitter is correct but the TTS task does `await full_synthesis(...)` per chunk, which negates streaming because the TTS vendor only emits bytes at the end. Verify with `tts.first_audio` event firing on actual first byte.

## 5. Common mistakes

- **Flushing on every token.** Each TTS request has a setup cost. Flushing per token blows the budget.
- **Flushing only at end-of-stream.** You just undid streaming.
- **Unbounded audio queue.** Barge-in appears to "lag" because 2 seconds of audio are pre-rendered and the drain task keeps sending.
- **No barge-in state in the LLM history.** Assistant turn is stored as the full generated text; next turn the LLM claims to have said something the user never heard. Truncate at the last played byte.
- **Resampling in the TTS task.** The TTS task becomes bottlenecked on a CPU-bound resample, synthesis stops, audio under-runs, user hears gaps. Resample in the drain task.
- **No cancellation on the LLM iterator.** `await llm_iter.aclose()` is required; otherwise the LLM keeps generating (and getting billed) after barge-in.
- **Using `asyncio.create_task` without a handle.** The task can be GC'd mid-run. Always keep a reference.
- **Mixing threads and asyncio.** Vendor SDKs sometimes return sync iterators. Wrap with `asyncio.to_thread` or use the async SDK; do not call sync from an event loop task directly.
- **Not instrumenting first-byte.** `tts.first_audio` must be emitted on the first non-empty frame from the queue, not on `stream()` return. The latter is API-internal and lies about TTFB.
- **Turning off streaming "to simplify tests."** Tests should mirror the production graph; if they don't stream, they test a product you don't ship.

## 6. References

Primary standards and relevant docs:

- Python `asyncio` — `https://docs.python.org/3/library/asyncio.html`
- Python `asyncio.Queue` (bounded queue, backpressure) — `https://docs.python.org/3/library/asyncio-queue.html`
- OpenTelemetry Tracing specification — `https://opentelemetry.io/docs/specs/otel/trace/`
- OpenTelemetry GenAI semantic conventions — `https://opentelemetry.io/docs/specs/semconv/gen-ai/`
- W3C WebRTC — `https://www.w3.org/TR/webrtc/`
- RFC 6716 — Opus codec — `https://datatracker.ietf.org/doc/html/rfc6716`
- Unicode Line Breaking Algorithm (for punctuation edge cases) — `https://www.unicode.org/reports/tr14/`

Browser APIs (for the drain-to-transport side):

- MDN — HTMLMediaElement — `https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement`
- MDN — Web Audio API — `https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API`

Governance / risk anchors (the barge-in behavior and context-truncation are also a privacy/safety concern — the agent must not later claim to have said something the user never heard):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises:

- exercise-01 — Mouth-to-mouth budget — the budget this exercise earns the biggest chunk of
- exercise-02 — OpenTelemetry spans — the events the overlap metric reads
- mod-106 ex-03 — Interrupt path — the barge-in mechanics this graph supports
- exercise-05 — Latency budget CI gate — asserts the overlap metric stays positive

Practitioner implementation examples:

- Pipecat framework streaming pipeline — `https://docs.pipecat.ai/`
- LiveKit Agents streaming TTS — `https://docs.livekit.io/agents/`
- Vocode streaming agent architecture — `https://docs.vocode.dev/`

Source policy note. Vendor SDK iterator shapes change release-to-release. The skeleton here is deliberately SDK-agnostic; wire the final adapter against the current SDK docs at implementation time, not from memory.
