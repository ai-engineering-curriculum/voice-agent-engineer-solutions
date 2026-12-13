# exercise-02 — Per-Leg Measurement with OpenTelemetry Spans — Reference Solution

## 1. Solution overview

Exercise-01 produced a **budget** — a design document saying "the endpointer should be ≤ 400 ms p95, LLM TTFT ≤ 500 ms p95, mouth-to-mouth ≤ 800 ms p50." This exercise produces the **evidence**: an OpenTelemetry-instrumented voice pipeline that emits one span per leg, with the leg boundaries identical to the ones named in the budget, so you can graph and alert on the real numbers instead of arguing about them.

The hard parts are not "how do I create a span." They are:

1. **Where the leg boundaries live.** A span that says "LLM" with start = `client.chat.completions.create()` return value and end = iterator exhaustion is useless, because the TTFT that matters is *at the first streamed token*, not at request setup and not at generation end.
2. **Trace continuity across processes.** Mic frames are captured in a browser, VAD runs in a worker, STT lives at a vendor, LLM lives at another vendor, TTS at a third. Spans in those processes have to belong to the same trace, which means the trace context has to propagate through WebSockets and gRPC streams that don't natively carry W3C traceparent headers.
3. **Semantic conventions.** Use OpenTelemetry's GenAI semantic conventions for LLM/STT/TTS attributes so your dashboards don't invent a new vocabulary that no tool knows how to graph.

This solution gives:

- A Python streaming-voice-agent skeleton with OTEL spans at every leg boundary from exercise-01.
- The exact attribute keys to use (GenAI semantic conventions where available; local keys where not, namespaced `voice.*`).
- A browser-side instrumentation sketch and the trace-context propagation plumbing.
- A validation plan using a local Jaeger/Tempo + Grafana so you can confirm the trace shape.

<!-- verify-at-runtime: OpenTelemetry Python SDK, OTEL semantic conventions, and the exporter API surface still change between minor releases. Pin versions; re-check the semconv page before generalizing attribute keys. -->

## 2. Implementation

### 2.1 The span tree you want

```
trace: call.turn
├── capture.frame             (per-frame; usually sampled, not fully traced)
├── vad.endpoint              (t₀ = span end — this is the anchor)
├── stt.stream                (parent of the per-stream events)
│   ├── stt.first_partial     (event, not span)
│   └── stt.final             (span, ends when final transcript delivered)
├── llm.generate              (OpenTelemetry GenAI span)
│   ├── llm.first_token       (event, not span — attach timestamp attribute)
│   └── llm.tool.<tool_name>  (one span per tool round)
├── tts.synthesize            (span; TTFB = time to first_audio event)
│   └── tts.first_audio       (event, not span)
├── downlink.network          (often implicit — WebRTC egress)
└── playback.first_frame      (t₁ = this event — the mouth-to-mouth anchor)
```

Design notes:

- **Events, not spans, for "first X."** First-partial-STT, first-LLM-token, first-TTS-audio, first-playback-frame are *timestamps*, not durations. Model them as span events so you can compute `event.ts - span.start_ts` without inventing zero-duration spans.
- **One trace per turn, not per call.** A 10-minute call can have 60 turns. A per-call trace has 60 subtrees and is impossible to graph. Use a per-turn trace, with a `call.id` and `turn.index` on every span so you can group by call when needed.
- **t₀ is `vad.endpoint` span end**, and **t₁ is `playback.first_frame` event**. These are the two anchors exercise-01 defined. Every per-leg duration is relative to one of these.

### 2.2 Python server — wiring the SDK

```python
# requirements: opentelemetry-api, opentelemetry-sdk,
#               opentelemetry-exporter-otlp-proto-grpc,
#               opentelemetry-instrumentation-grpc (optional)

from opentelemetry import trace
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

resource = Resource.create({
    "service.name": "voice-agent",
    "service.namespace": "voice",
    "service.version": "0.1.0",
    # Resource-level attrs so every span is grouped right in the UI.
    "deployment.environment": "staging",
    "cloud.region": "us-east-1",
})

provider = TracerProvider(resource=resource)
exporter = OTLPSpanExporter(endpoint="http://otel-collector:4317", insecure=True)
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("voice.turn", "0.1.0")
```

Three decisions worth explicit rationale:

- **Resource attributes, not span attributes, for service/env/region.** Resources are deduped once per process; sticking them on every span wastes bytes and tags the wrong level.
- **Batch, not simple, processor.** Simple processor blocks hot paths; batch defers export to a background thread. For a voice agent, latency of the *tracing* code matters because you're already at the edge of the budget.
- **OTLP over gRPC.** Jaeger-direct and Zipkin exporters still work but OTLP is the forward-compatible wire. Any backend (Jaeger, Tempo, Honeycomb, Datadog, AWS X-Ray) accepts OTLP.

### 2.3 Per-leg instrumentation

```python
import time
from contextlib import contextmanager
from opentelemetry.trace import Status, StatusCode

CALL_ID_KEY = "voice.call.id"
TURN_IDX_KEY = "voice.turn.index"

@contextmanager
def turn_span(call_id: str, turn_index: int):
    """Root span for one user turn. t0 is the vad.endpoint child; t1 is the playback.first_frame event."""
    with tracer.start_as_current_span(
        "call.turn",
        attributes={
            CALL_ID_KEY: call_id,
            TURN_IDX_KEY: turn_index,
            "voice.transport": "webrtc",
            "voice.codec.in": "opus/48000/2",
            "voice.codec.out": "opus/48000/2",
        },
    ) as span:
        yield span

async def process_turn(call_id: str, turn_index: int, audio_in):
    with turn_span(call_id, turn_index) as root:
        # --- VAD / endpointer -------------------------------------------------
        with tracer.start_as_current_span(
            "vad.endpoint",
            attributes={
                "voice.vad.engine": "silero",
                "voice.vad.min_silence_ms": 300,
            },
        ) as vad_span:
            transcript_frames = await endpointer(audio_in)
            vad_span.set_attribute("voice.vad.trailing_silence_ms", 320)
            # end of this span == t0 (user EoU)

        # --- STT --------------------------------------------------------------
        with tracer.start_as_current_span(
            "stt.stream",
            attributes={
                # GenAI-ish keys; STT is not formally in GenAI semconv yet.
                "voice.stt.vendor": "deepgram",
                "voice.stt.model": "nova-2",
                "voice.stt.language": "en",
                "voice.stt.mode": "streaming",
            },
        ) as stt_span:
            first_partial_ts = None
            async for ev in stt_stream(transcript_frames):
                if ev.kind == "partial" and first_partial_ts is None:
                    first_partial_ts = time.monotonic_ns()
                    stt_span.add_event(
                        "stt.first_partial",
                        attributes={"voice.stt.partial_text_len": len(ev.text)},
                    )
                elif ev.kind == "final":
                    stt_span.set_attribute("voice.stt.final_text_len", len(ev.text))
                    stt_span.set_attribute(
                        "voice.stt.final_latency_ms",
                        (time.monotonic_ns() - stt_span.start_time) / 1e6,
                    )
                    final_text = ev.text
                    break

        # --- LLM --------------------------------------------------------------
        with tracer.start_as_current_span(
            "llm.generate",
            # Follow OpenTelemetry GenAI semantic conventions where applicable.
            attributes={
                "gen_ai.system": "openai",
                "gen_ai.request.model": "gpt-4o-mini",
                "gen_ai.operation.name": "chat",
                "gen_ai.request.max_tokens": 256,
                "gen_ai.request.temperature": 0.3,
            },
        ) as llm_span:
            first_token_ts = None
            text_chunks = []
            async for tok in llm_stream(final_text):
                if first_token_ts is None:
                    first_token_ts = time.monotonic_ns()
                    llm_span.add_event("llm.first_token")
                    # TTFT is what the budget cares about.
                text_chunks.append(tok.text)
                # When the running text ends in . ! ? and we're past N tokens,
                # start TTS. See exercise-03 for the full streaming graph.
                if ready_to_speak(text_chunks):
                    break
            llm_span.set_attribute(
                "gen_ai.response.finish_reasons", ["sentence_boundary"],
            )

        # --- TTS --------------------------------------------------------------
        with tracer.start_as_current_span(
            "tts.synthesize",
            attributes={
                "voice.tts.vendor": "openai",
                "voice.tts.model": "tts-1",
                "voice.tts.voice": "alloy",
                "voice.tts.format": "pcm_16000",
                "voice.tts.mode": "streaming",
                "voice.tts.input_text_len": sum(len(c) for c in text_chunks),
            },
        ) as tts_span:
            first_audio_ts = None
            async for chunk in tts_stream("".join(text_chunks)):
                if first_audio_ts is None:
                    first_audio_ts = time.monotonic_ns()
                    tts_span.add_event(
                        "tts.first_audio",
                        attributes={"voice.tts.first_byte_size": len(chunk)},
                    )
                await send_to_transport(chunk)

        # --- Playback (observed on the client; sent back via signaling) -------
        root.add_event("playback.first_frame.observed_client_ts_pending")
        # The real timestamp arrives from the browser (see §2.5). The root span
        # cannot end here — it has to stay open until the client reports t1.
```

Two structural points:

- **The root span stays open until the client reports playback.** If the server ends the root at the moment it sent the first TTS frame, mouth-to-mouth is unmeasurable. Keep the root span alive and bridge the client-reported timestamp as an event.
- **No span should swallow exceptions silently.** On any vendor error, `span.record_exception(e)` + `span.set_status(Status(StatusCode.ERROR))`. Missing error status is the number-one reason "my dashboard looks clean but my calls are failing."

### 2.4 Attribute hygiene — use GenAI semconv where it exists

OpenTelemetry has a GenAI semantic convention for LLM spans (and increasingly for other model categories). Use the prescribed keys so your Grafana queries work across vendors. The important ones for a voice agent:

| Attribute | Meaning | Where to set |
|---|---|---|
| `gen_ai.system` | Provider (`openai`, `anthropic`, `vertex_ai`, …) | `llm.generate` |
| `gen_ai.request.model` | Model id as sent to the API | `llm.generate` |
| `gen_ai.response.model` | Model id as returned (can differ with aliasing) | `llm.generate` |
| `gen_ai.operation.name` | `chat`, `tool_call`, `embedding` | `llm.generate` |
| `gen_ai.usage.input_tokens` | Token counts — needed for cost dashboards | `llm.generate` on completion |
| `gen_ai.usage.output_tokens` | Same | `llm.generate` on completion |
| `gen_ai.request.temperature` / `top_p` / `max_tokens` | Request shape | `llm.generate` |
| `server.address` / `server.port` | Vendor endpoint — not the LLM, but the HTTP host | all vendor spans |
| `http.response.status_code` / `error.type` | Standard HTTP semconv | all vendor spans |

STT and TTS do not yet have ratified GenAI semconv. The local convention above (`voice.stt.*`, `voice.tts.*`) is the practical choice — namespace clearly, document in a shared README, and migrate if/when OpenTelemetry publishes the standard. Check `https://opentelemetry.io/docs/specs/semconv/` before generalizing.

### 2.5 Trace-context propagation across the WebRTC boundary

The hardest part. The browser is not an OTEL process — but it is where t₁ is measured. Pattern:

1. **Server is the source of truth** for the trace id. It's created when `call.turn` starts.
2. **Server sends `traceparent`** to the browser over the existing control plane (WebRTC data channel, the signaling WebSocket, or an HTTP header on the signaling response). Use W3C Trace Context (`traceparent` header format) — `https://www.w3.org/TR/trace-context/`.
3. **Browser records a local high-resolution timestamp** (`performance.now()` tied to `performance.timeOrigin`) at the moment the first inbound audio frame is played out of `<audio>`.
4. **Browser POSTs the timestamp back** to the server with the `traceparent` on the `baggage` header or body.
5. **Server bridges** by adding a span event to the still-open `call.turn` root span: `playback.first_frame` with `voice.playback.client_monotonic_ns` and the client clock-skew estimate.

The minimal client-side bridge:

```js
// mod-109 ex-02 — client-side t1 bridge
const traceparent = receivedFromServer();   // e.g., over signaling
const audioEl = document.querySelector('audio#remote');

audioEl.addEventListener('playing', once(async () => {
  // performance.now() is monotonic; performance.timeOrigin is the wall-clock anchor.
  const clientTs = performance.timeOrigin + performance.now();
  await fetch('/voice/playback/first-frame', {
    method: 'POST',
    headers: { 'traceparent': traceparent, 'content-type': 'application/json' },
    body: JSON.stringify({ client_ts_ms: clientTs }),
  });
}));

function once(fn) {
  let fired = false;
  return (ev) => { if (!fired) { fired = true; fn(ev); } };
}
```

`audio.addEventListener('playing', …)` is the closest the Web Audio API gives you to "the first frame rendered." It's approximate — there is still OS buffer delay — but it is the same approximation every browser call makes, so trend lines are valid. See the HTMLMediaElement `playing` event (`https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/playing_event`).

### 2.6 Collector configuration — where spans go

Use an OTEL Collector (`https://opentelemetry.io/docs/collector/`) in front of your storage backend. Sample config:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
processors:
  batch: { timeout: 5s, send_batch_size: 512 }
  # Keep 100% of traces that exceeded the latency budget; sample the rest.
  tail_sampling:
    decision_wait: 10s
    policies:
      - name: slow-turns
        type: latency
        latency: { threshold_ms: 800 }
      - name: errored-turns
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: probabilistic
        type: probabilistic
        probabilistic: { sampling_percentage: 10 }
exporters:
  otlp/jaeger:
    endpoint: jaeger:4317
    tls: { insecure: true }
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, tail_sampling]
      exporters: [otlp/jaeger]
```

Two reasons to use tail sampling for this workload:

- **Keep the interesting traces.** You want 100% of slow turns and 100% of errors; dropping those randomly is what everyone regrets after their first production incident.
- **Drop the boring ones.** Full sampling at 1000 turns/sec is expensive. 10% probabilistic + "keep anything slow" is the right default.

### 2.7 Dashboards

Three Grafana panels pay for themselves:

1. **Per-leg p50 / p95 / p99 over time.** One panel per leg: `vad.endpoint`, `stt.final_latency_ms`, `llm.first_token - llm.generate.start`, `tts.first_audio - tts.synthesize.start`, `playback.first_frame - call.turn.start`. Alerts fire when any leg crosses its budget from exercise-01.
2. **Mouth-to-mouth heatmap.** Y-axis = latency, X-axis = time, color = count. The bimodality (warm vs cold) becomes visible here; so does vendor spike behavior.
3. **Overlap efficiency.** `tts.first_audio_ts - llm.first_token_ts` — positive means TTS starts after the first LLM token (good, you're streaming); near zero means fully overlapped; large positive means you're not streaming at all. This is the "did exercise-03 land" dashboard.

## 3. Validation steps

1. **Run the local stack.** `docker compose up` an OTEL collector + Jaeger (or Tempo + Grafana). Jaeger's `all-in-one` image is enough for development: `jaegertracing/all-in-one:latest`.
2. **Fire one turn.** Confirm the trace shows the span tree from §2.1 with the five expected children: `vad.endpoint`, `stt.stream`, `llm.generate`, `tts.synthesize`, `playback.first_frame` event.
3. **Verify anchor events.** In the trace timeline, `vad.endpoint` end should precede `stt.stream` start by < 10 ms; `playback.first_frame` event should be the latest timestamp under `call.turn`.
4. **Verify events, not spans.** `stt.first_partial`, `llm.first_token`, `tts.first_audio` must be *events* on their parent spans. If they show up as spans, you'll double-count duration.
5. **Verify GenAI attributes.** Open the `llm.generate` span in Jaeger; confirm `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.*` are present.
6. **Verify client bridge.** Watch the server log: after the first audio plays, the POST /voice/playback/first-frame should land and attach the `playback.first_frame` event to the still-open root span. The root span then ends. Trace duration ≈ true mouth-to-mouth.
7. **Kill a vendor connection mid-turn** and confirm the relevant span has `error.type` and `span.status = Error`. The root span should still end.
8. **Measure the overhead.** Run the same pipeline with and without the SDK; the p99 delta should be < 2 ms per turn. If OTEL adds more than that, your exporter is sync or you're spamming attributes.
9. **Verify sampling.** Run a 1000-turn load test with the tail sampler configured. Confirm all traces that exceeded 800 ms are stored; a random ~10% of fast ones are stored.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Span tree matches budget legs | 20 % | Five expected child spans; root wraps the turn | Events (not spans) used for first-X timestamps |
| Anchor events correct | 15 % | t₀ = `vad.endpoint` end; t₁ = `playback.first_frame` event; root ends at t₁ | Client clock skew accounted for in a span attribute |
| Semantic conventions | 15 % | GenAI semconv used on `llm.generate`; local namespace is consistent | STT/TTS attribute keys match a documented local README |
| Trace context propagation | 15 % | `traceparent` crosses into browser over signaling or data channel | `baggage` used for non-identifier hints; propagation tested across restart |
| Exporter + collector setup | 10 % | OTLP/gRPC → collector → backend; batch processor | Tail-sampling policy preserving 100% of slow / errored turns |
| Error handling | 10 % | Vendor errors recorded with `span.record_exception` + `Error` status | Error attributes map to the budget's risk register |
| Dashboards | 10 % | Per-leg p50/p95 panels; mouth-to-mouth heatmap | Overlap efficiency panel (`tts.first_audio - llm.first_token`) |
| Overhead budget | 5 % | OTEL adds < 2 ms p99 to the turn | Benchmark published; attributes kept to ≤ ~15 per span |

Below 70 % is a rewrite. Most common failure: emitting one gigantic span with 30 events and no children, which is unsearchable in Jaeger and can't be aggregated in Grafana.

## 5. Common mistakes

- **Starting a span and never ending it.** Hot path exits early, span leaks. Always use `with tracer.start_as_current_span(...)` or an equivalent async context manager; never the bare `.start_span()` without a corresponding `.end()`.
- **Modeling "first token" as a zero-duration span.** It inflates span count, has nothing to end, and breaks every "duration" query. Use events.
- **Putting PII in attributes.** Full transcripts, user names, phone numbers should not be attributes. Attribute lengths (`voice.stt.final_text_len`) and hashes are fine; the raw text is not. OWASP ML Top 10 (LLM02 "sensitive information disclosure") treats observability leakage as a real class of risk.
- **Logging the trace id but not the span id.** A log line without `trace_id` + `span_id` can't be correlated. Use the OTEL log integration (Python: `opentelemetry-instrumentation-logging`) or add both ids to your structured log format.
- **Sampling the trace *head* at 10%.** Head sampling means you lose 90% of errored turns. Use tail sampling with latency + error policies.
- **Forgetting to propagate across worker threads.** Python's `concurrent.futures.ThreadPoolExecutor` does not carry context by default. Wrap submissions with `trace.use_span(...)` or use `opentelemetry-instrumentation-threading`.
- **Embedding provider latency only, not wall clock.** Vendor SDKs often return a `response_ms` number; that is API-internal, not end-to-end. Measure wall clock with `time.monotonic_ns()` on either side of the streaming iterator.
- **Not pinning versions.** OTEL Python SDK minor versions do move. Pin `opentelemetry-api`, `opentelemetry-sdk`, `opentelemetry-semantic-conventions` in your lock file. The semconv package is where the GenAI keys land.
- **Ignoring client-side time entirely.** If t₁ is observed on the server at the moment TTS begins streaming out, you are not measuring mouth-to-mouth; you are measuring mouth-to-wire. The client bridge is the whole point.
- **One trace per call.** Sixty turns under one root means every turn's p95 is lost in the noise. One trace per turn, with `voice.call.id` and `voice.turn.index` as attributes, is the right granularity.

## 6. References

Primary standards:

- OpenTelemetry documentation — `https://opentelemetry.io/docs/`
- OpenTelemetry Tracing specification — `https://opentelemetry.io/docs/specs/otel/trace/`
- OpenTelemetry Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- OpenTelemetry GenAI semantic conventions — `https://opentelemetry.io/docs/specs/semconv/gen-ai/`
- W3C Trace Context (`traceparent` / `tracestate`) — `https://www.w3.org/TR/trace-context/`
- W3C Baggage — `https://www.w3.org/TR/baggage/`
- OpenTelemetry Collector — `https://opentelemetry.io/docs/collector/`
- OpenTelemetry Python SDK — `https://opentelemetry.io/docs/languages/python/`
- Jaeger — `https://www.jaegertracing.io/docs/`
- Grafana Tempo — `https://grafana.com/docs/tempo/latest/`

Browser APIs:

- MDN — `performance.timeOrigin` — `https://developer.mozilla.org/en-US/docs/Web/API/Performance/timeOrigin`
- MDN — HTMLMediaElement `playing` event — `https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/playing_event`
- W3C High Resolution Time — `https://www.w3.org/TR/hr-time-3/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises:

- exercise-01 — Mouth-to-mouth budget breakdown — defines the anchor events used here
- exercise-03 — Streaming graph with TTS start on first LLM token — the `tts.first_audio - llm.first_token` overlap panel
- exercise-05 — Latency budget CI gate — consumes the spans this exercise emits

Practitioner implementation examples (use as patterns, not as authority):

- LiveKit Agents telemetry hooks — `https://docs.livekit.io/agents/`
- Pipecat observability — `https://docs.pipecat.ai/`

Source policy note. OTEL semconv — especially around GenAI — is a moving target. Where this doc shows `gen_ai.*` keys, they come from the GenAI semconv page above; re-check for renames and deprecations at the next review. All attribute keys outside the official spec are documented with the `voice.*` namespace so a future migration is a search-and-replace, not a rewrite.
