# exercise-06 — Instrument the Voice Stack — OTel GenAI Semconv + Voice Attributes + WebRTC Stats on One Plane — Reference Solution

## 1. Solution overview

Every other exercise in this module reads from the same place: an OpenTelemetry trace per turn, with LLM and STT and TTS spans, voice-specific attributes, and the WebRTC transport-stats stream joined in. This exercise builds that plane. Done right, it is the single piece of infrastructure that turns disconnected component instrumentation into a joinable trace a human can read and a dashboard can graph.

Three well-known specs anchor the design:

1. **OpenTelemetry Trace semantic conventions.** Standard attribute keys that every observability backend understands.
2. **OpenTelemetry GenAI semantic conventions.** The newer, LLM/STT/TTS-specific attribute namespace (`gen_ai.*`) for prompt/completion/model/request/response metadata.
3. **W3C WebRTC Statistics API (`getStats()`)**. The browser/SDK-side stream of transport KPIs (jitter, packet loss, round-trip time, played-out silence, playout delay) that explain mouth-to-mouth outside of the server's visibility.

The output of this exercise:

- A span tree per turn (not per call) with explicit boundaries that match mod-109 ex-01's budget.
- Attribute keys that follow GenAI semconv where it exists, and are namespaced `voice.*` / `webrtc.*` where it does not.
- A collector pipeline that joins WebRTC stats emitted from the client with server spans using a propagated trace context.
- A redaction stage so traces never carry raw PII (ties to mod-108 ex-02).
- Dashboards and alerts that the rest of this module's harnesses consume directly.

<!-- verify-at-runtime: OpenTelemetry semantic conventions — including the GenAI namespace — and the WebRTC statistics specification are under active maintenance. Pin a version of each in versions.lock and re-check the §6 links before changing attribute keys. -->

## 2. Implementation

### 2.1 The span tree

One trace per **turn**, not per call. A 10-minute call has 60 turns = 60 traces; each trace has a `call.id` attribute for grouping. Per mod-109 ex-02:

```
trace: call.turn
├── capture.session               (sampled spans, not every frame)
├── vad.endpoint                  (t₀ anchor = this span's end)
├── stt.stream                    (gen_ai.operation.name=stt)
│   ├── event: stt.first_partial  (zero-duration event, not a span)
│   └── stt.final                 (gen_ai.response.text attribute)
├── llm.generate                  (gen_ai.operation.name=chat / embeddings / tool_use)
│   ├── event: llm.first_token
│   └── llm.tool.<name>           (one span per tool round-trip)
├── tts.synthesize                (gen_ai.operation.name=tts)
│   ├── event: tts.first_audio
│   └── tts.stream.frame          (optional sampled subspan)
├── webrtc.egress                 (joined from client; §2.6)
└── event: playback.first_frame   (t₁ anchor = this event)
```

Design decisions worth defending:

- **Trace per turn.** A per-call trace is a 60-subtree tangle that no dashboard will graph cleanly. A per-turn trace is a graph. `call.id` groups them.
- **Events, not spans, for "first X."** First-partial, first-token, first-audio, first-playback-frame are *timestamps*, not durations. Store as span events with timestamp + attributes; derive latencies in the harness.
- **`vad.endpoint` end time is `t₀`; `playback.first_frame` event is `t₁`.** These are the budget's anchors (mod-109 ex-01); every per-leg duration is relative to one of them.
- **Tool calls are children of `llm.generate`**, one span each. Nested tool calls (the model calls tool A, uses its result, calls tool B) are siblings under the same `llm.generate` parent.

### 2.2 Attribute vocabulary — follow semconv or namespace cleanly

Rule: if OpenTelemetry's semantic conventions define a key, use it exactly. If they do not, namespace under `voice.*` or `webrtc.*`. Do not invent keys in the vendor's namespace; do not reuse keys with slightly different semantics.

#### 2.2.1 GenAI semconv (per the OTel GenAI namespace)

Use the current GenAI conventions for operation, model, token, and finish metadata. Typical keys (verify current names at `https://opentelemetry.io/docs/specs/semconv/gen-ai/` — the namespace has evolved and is still stabilizing):

| OTel GenAI key (as of writing) | Applies to | Example |
|---|---|---|
| `gen_ai.system` | vendor family | `"openai"`, `"anthropic"`, `"google"` |
| `gen_ai.operation.name` | span kind | `"chat"`, `"text_completion"`, `"embeddings"`, `"stt"`, `"tts"` (see note) |
| `gen_ai.request.model` | request model id | `"gpt-4o-2024-08-06"` |
| `gen_ai.response.model` | returned/served model id | may differ when a vendor silently swaps |
| `gen_ai.usage.input_tokens` | request tokens | numeric |
| `gen_ai.usage.output_tokens` | response tokens | numeric |
| `gen_ai.response.finish_reasons` | finish | `["stop"]`, `["tool_calls"]` |
| `gen_ai.response.id` | vendor response id | opaque |

Note: STT and TTS keys under GenAI semconv are newer than chat keys; when the exact key is not yet in the spec revision you pinned, extend with `voice.*` and plan a migration PR when the spec stabilizes. Record the semconv version in `versions.lock`.

#### 2.2.2 Voice attributes (`voice.*`)

Keys that extend GenAI semconv for voice-specific concerns:

| Key | Applies to | Example / units |
|---|---|---|
| `voice.turn.index` | all spans | integer |
| `voice.call.id` | all spans | opaque |
| `voice.language.input` | `stt.*`, `llm.*` | BCP-47 |
| `voice.language.output` | `tts.*` | BCP-47 |
| `voice.audio.sample_rate_hz` | `stt.*`, `tts.*` | 16000 |
| `voice.audio.encoding` | `stt.*`, `tts.*`, `webrtc.*` | `"pcm16"`, `"opus"` |
| `voice.vad.state` | event on `vad.endpoint` | `"speech"`, `"silence"` |
| `voice.vad.confidence` | event attr | 0..1 |
| `voice.endpoint.pause_ms` | `vad.endpoint` attr | ms |
| `voice.stt.is_final` | `stt.*` | bool |
| `voice.stt.alignment_ref` | `stt.final` | opaque ref |
| `voice.tts.voice_id` | `tts.*` | string |
| `voice.tts.first_audio_ms_since_t0` | `tts.first_audio` event | ms |
| `voice.m2m_ms` | `playback.first_frame` event | ms (derived) |
| `voice.barge_in.detected_ms_since_t0` | event on `vad.endpoint` | ms |
| `voice.barge_in.stop_ms_since_t0` | event | ms |
| `voice.safety.hit` | any span | bool; ties mod-108 ex-01 |

#### 2.2.3 WebRTC attributes (`webrtc.*`)

Mirror the names from W3C WebRTC Statistics (`https://www.w3.org/TR/webrtc-stats/`) under the `webrtc.*` namespace to preserve mapping:

| Key | Applies to | Example / units |
|---|---|---|
| `webrtc.peer_connection.id` | session span | opaque |
| `webrtc.transport.dtls_state` | `webrtc.egress` | string |
| `webrtc.inbound_rtp.jitter_ms` | `webrtc.egress` | ms |
| `webrtc.inbound_rtp.packets_lost` | `webrtc.egress` | count |
| `webrtc.inbound_rtp.packets_received` | `webrtc.egress` | count |
| `webrtc.outbound_rtp.packets_sent` | `webrtc.egress` | count |
| `webrtc.outbound_rtp.target_bitrate_bps` | `webrtc.egress` | bps |
| `webrtc.remote_inbound_rtp.round_trip_time_s` | `webrtc.egress` | seconds |
| `webrtc.media_playout.played_samples` | `webrtc.egress` | samples |
| `webrtc.media_playout.total_samples_duration` | `webrtc.egress` | seconds |
| `webrtc.media_playout.total_playout_delay` | `webrtc.egress` | seconds |
| `webrtc.media_source.audio_level` | `webrtc.egress` | 0..1 |

Follow the current spec revision for exact field names; keep the mapping under `versions.lock`.

### 2.3 Python server — SDK wiring

Use the OpenTelemetry Python SDK with an OTLP exporter and a configured processor chain (redactor → batch → exporter).

```python
# telemetry.py
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource

RESOURCE = Resource.create({
    "service.name":    "voice-agent",
    "service.version": GIT_SHA,
    "deployment.environment": ENV,
})
provider = TracerProvider(resource=RESOURCE)
provider.add_span_processor(RedactionProcessor())
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter()))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("voice-agent")
```

Instrument each leg. The key pattern is: start the leg span; emit "first X" as a span event; set attributes with the semconv keys; record exceptions; end the span at the semantically meaningful boundary.

```python
# stt.py
async def transcribe(stream, turn_ctx):
    with tracer.start_as_current_span("stt.stream") as span:
        span.set_attribute("gen_ai.operation.name", "stt")
        span.set_attribute("gen_ai.request.model",  STT_MODEL)
        span.set_attribute("voice.turn.index", turn_ctx.index)
        span.set_attribute("voice.language.input", turn_ctx.language)
        got_first = False
        async for partial in stream:
            if not got_first:
                span.add_event("stt.first_partial")
                got_first = True
            # ...stream handling...
        final = await stream.final()
        span.set_attribute("gen_ai.response.text", redact(final.text))
        span.set_attribute("voice.stt.is_final", True)
        return final
```

```python
# llm.py
async def generate(messages, turn_ctx, tools):
    with tracer.start_as_current_span("llm.generate") as span:
        span.set_attribute("gen_ai.operation.name", "chat")
        span.set_attribute("gen_ai.system",         "openai")
        span.set_attribute("gen_ai.request.model",  LLM_MODEL)
        span.set_attribute("voice.turn.index", turn_ctx.index)
        first_token = False
        async for chunk in openai_stream(messages, tools):
            if chunk.is_token and not first_token:
                span.add_event("llm.first_token")
                first_token = True
            if chunk.is_tool_call:
                await _trace_tool_call(chunk, turn_ctx)
        span.set_attribute("gen_ai.response.model",    actual_model_served)
        span.set_attribute("gen_ai.usage.input_tokens",  usage.input)
        span.set_attribute("gen_ai.usage.output_tokens", usage.output)
        span.set_attribute("gen_ai.response.finish_reasons", finish)
```

```python
# tts.py
async def synthesize(text, turn_ctx):
    with tracer.start_as_current_span("tts.synthesize") as span:
        span.set_attribute("gen_ai.operation.name", "tts")
        span.set_attribute("gen_ai.request.model",  TTS_MODEL)
        span.set_attribute("voice.tts.voice_id",    TTS_VOICE_ID)
        span.set_attribute("voice.turn.index", turn_ctx.index)
        first = False
        async for frame in tts_stream(text):
            if not first:
                span.add_event("tts.first_audio",
                               attributes={"voice.tts.first_audio_ms_since_t0":
                                           ms_since(turn_ctx.t0)})
                first = True
            await send_to_client(frame)
```

### 2.4 Trace context propagation

The hard part isn't creating spans; it's making sure the client's spans are in the same trace as the server's.

- **Browser side.** On connect, generate or inject a W3C `traceparent` value and attach it to every connect/signaling request. The WebRTC data channel does not carry HTTP headers; propagate `traceparent` in the application-level turn message (`turn.start`) that the client emits when the user begins speaking.
- **Signaling (WebSocket/gRPC).** For WebSockets, send the `traceparent` in the first application-level frame of a turn. For gRPC, use the OpenTelemetry gRPC instrumentation; it propagates via metadata automatically.
- **Edge vs origin.** If the connection goes through an SFU/TURN relay, verify that trace headers survive the hop. SFUs tend to strip application headers; route trace context through the signaling plane instead of trying to tunnel it in RTP.
- **One span root per turn.** The browser's turn root span starts at mic-open or VAD speech-onset; the server attaches its spans as children using the propagated context.

### 2.5 Client-side instrumentation (browser)

Use `@opentelemetry/sdk-trace-web` with a context manager that aligns with your turn lifecycle. Minimal shape:

```js
// client/telemetry.js
import { WebTracerProvider } from "@opentelemetry/sdk-trace-web";
import { OTLPTraceExporter } from "@opentelemetry/exporter-trace-otlp-http";
import { BatchSpanProcessor } from "@opentelemetry/sdk-trace-base";

const provider = new WebTracerProvider();
provider.addSpanProcessor(new BatchSpanProcessor(new OTLPTraceExporter({
  url: "/v1/traces",
})));
provider.register();
const tracer = provider.getTracer("voice-agent-client");
```

```js
// client/turn.js
async function runTurn() {
  const turnSpan = tracer.startSpan("turn.client");
  const ctx = trace.setSpan(context.active(), turnSpan);
  await context.with(ctx, async () => {
    const traceparent = currentTraceparent();          // W3C propagator
    socket.send({type: "turn.start", traceparent});    // server attaches via this

    // mic → VAD → send audio...
    // on playback first frame:
    turnSpan.addEvent("playback.first_frame", {
      "voice.m2m_ms": nowMs() - t0,
    });
    // periodically sample WebRTC stats:
    await publishWebRTCStats(peerConn);
  });
  turnSpan.end();
}
```

### 2.6 Joining WebRTC stats into the trace

`RTCPeerConnection.getStats()` returns a dictionary of `RTCStats` objects. Sample at 1 Hz and at key transitions (turn boundary, barge-in). Each sample becomes a span event on `webrtc.egress`, with per-report attributes namespaced by stat type (`inbound_rtp`, `outbound_rtp`, `remote_inbound_rtp`, `media_playout`, `media_source`, `transport`).

```js
// client/webrtc_stats.js
async function publishWebRTCStats(pc) {
  const report = await pc.getStats();
  const span = tracer.startSpan("webrtc.egress");
  for (const stat of report.values()) {
    const prefix = `webrtc.${stat.type}`;
    for (const [k, v] of Object.entries(stat)) {
      if (typeof v !== "string" && typeof v !== "number") continue;
      span.setAttribute(`${prefix}.${k}`, v);
    }
  }
  span.end();
}
```

Rules:

- **One `webrtc.egress` span per sample.** Attributes can grow large; sample rather than packing every stat into one giant span.
- **Normalize units.** W3C stats use heterogeneous units (bytes vs bits, seconds vs ms). Record raw values; derive units in the harness. Do not silently convert in the span.
- **Join on `voice.call.id` + `webrtc.peer_connection.id`.** You want to be able to go from a trace to the call and back.

### 2.7 Redaction

A span attribute is a serialized string shipped to a backend. PII must never leave the trust boundary unredacted.

```python
# redaction.py
class RedactionProcessor(SpanProcessor):
    def on_end(self, span):
        for key in ("gen_ai.response.text", "gen_ai.prompt.*",
                    "voice.stt.transcript", "voice.tts.text"):
            if key in span.attributes:
                span.set_attribute(key, pii_scrub(span.attributes[key]))
```

Rules:

- **Redact in-process**, not downstream. Once a span leaves the service, you have lost control.
- **Hash references, do not store text when possible.** Store a `*_ref` to a secured store; the backend joins when authorized.
- **Record scrub stats.** `voice.redaction.entities_removed` on the span lets you dashboard redaction coverage.

### 2.8 Sampling

- **Head-based sampling for high-cardinality production.** Sample at session start with a deterministic hash on `session_id` so a sampled call is sampled end-to-end.
- **Tail-based sampling for debugging and SLO work.** Keep 100 % of traces that failed, broke SLO, or crossed a drift threshold (ties to exercise-05).
- **Oversample new deploys.** Same philosophy as exercise-05: a release gets 100 % tracing for its first N minutes, then falls back to the base rate.

### 2.9 Collector pipeline

The OpenTelemetry Collector sits between services and the storage backend. Pipeline:

```
receiver (OTLP)
  → processor (attributes/add service metadata)
  → processor (filter: drop spans without required fields)
  → processor (tail-sampling)
  → processor (redaction audit — assert no PII patterns left)
  → exporter (Tempo / Jaeger / vendor)
  → exporter (metrics derivation: Prometheus for p50/p95 per leg)
```

Pin the collector version. A silent collector upgrade can change attribute semantics in subtle ways.

### 2.10 Metrics derived from spans

The exercises in this module all consume **either** raw traces (reconstruct a timeline) **or** metrics derived from spans (dashboards and alerts). Keep both; neither is a replacement.

| Metric | Derivation |
|---|---|
| Endpoint latency p50/p95 | `vad.endpoint.end − voice.user_speech_offset` |
| STT TTFP (time to first partial) | `stt.first_partial.ts − stt.stream.start` |
| LLM TTFT | `llm.first_token.ts − llm.generate.start` |
| TTS TTFB | `tts.first_audio.ts − tts.synthesize.start` |
| Mouth-to-mouth | `playback.first_frame.ts − vad.endpoint.end` |
| Tool-call latency per tool name | `llm.tool.<name>.duration` |
| Transport round-trip | `webrtc.remote_inbound_rtp.round_trip_time_s` (median/p95) |

Export these as RED metrics (rate, errors, duration) per leg for the dashboards that oncall sees.

### 2.11 Decision rationale — three choices worth defending

1. **Trace per turn, not per call.** Keeps spans scoped, graphs readable, and sampling simple. `call.id` is an attribute, not the trace key.
2. **GenAI semconv for what it covers; `voice.*` for the gap; W3C-aligned `webrtc.*` for transport.** Standard-first means dashboards, aggregators, and vendor tooling all understand your data. Namespaces for the gaps keep migration cost low when semconv catches up.
3. **Join WebRTC stats into the same trace, not a parallel system.** The alternative (metrics-only for transport) breaks "explain this slow turn" in production — you want to open one trace and see jitter, packet loss, and server-side latency together.

### 2.12 Governance and safety ties

- **NIST AI RMF — Govern 1.3 (Documented operations), Measure 2.7 (Monitoring), Manage 4.1 (Monitor).** Instrumentation is the monitoring fabric; redaction is the governance control around it.
- **OWASP ML Top 10 — ML09 (Output Integrity), ML06 (AI Supply Chain).** `gen_ai.request.model` vs `gen_ai.response.model` surfaces silent model swaps; redaction protects outputs from leaking back into logs.
- **MITRE ATLAS — AML.T0051 (Prompt Injection detection).** Attribute `voice.safety.hit` lets you correlate a safety-classifier firing with the trace that caused it; the join is what makes incident triage feasible.
- **Privacy / consent.** Redaction + hashing + ref-based storage with access controls is the trust-boundary line (ties to mod-108 ex-02 and ex-04). An unredacted trace shipped to a backend is a privacy incident; the collector's redaction-audit processor exists to make that a loud failure, not a silent one.
- **Observability as evidence.** Signed trace exports (C2PA, ties mod-108 ex-05) let you prove the sequence of events during an incident. Not every environment needs this; regulated verticals (healthcare, finance) often do.

## 3. Validation steps

1. **Semconv conformance.** For 20 recorded traces, run a validator that asserts every `gen_ai.*` key matches the pinned semconv revision. Unknown keys are reported, not silently accepted.
2. **Context propagation.** From a browser-triggered turn, assert the server's `llm.generate` span has the browser's root span as its ancestor (same `trace_id`). CI test with a headless browser.
3. **Anchor coverage.** For 100 sampled turns, every one has `vad.endpoint` end and `playback.first_frame` event. Missing anchors break downstream harnesses; treat as a hard regression.
4. **Redaction audit.** The collector's redaction-audit processor scans exported attributes against a PII regex panel. Zero hits should leave the collector; a hit raises an alert and halts the exporter.
5. **WebRTC stats presence.** For 50 real sessions, assert at least N `webrtc.egress` spans per session; the median should match the configured sampling rate.
6. **Unit normalization.** For a synthetic session, inject known-good values; assert the derived metrics (m2m, TTFT, TTFA) match within 5 ms.
7. **Sampler behavior.** With head-based sampling at 10 %, a session is either fully present or fully absent. Partial traces (some legs present, others missing) mean the propagator or sampler is misconfigured.
8. **Collector version drift.** Every exported trace carries the collector version in its resource attributes. A version diff since the last baseline triggers a review before shipping dashboards.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Span tree shape | 15 % | Trace-per-turn; anchors (`vad.endpoint`, `playback.first_frame`) present; tool calls as child spans | Nested-tool patterns tested; sampled subspans for streams |
| Attribute vocabulary | 15 % | GenAI semconv used where defined; `voice.*` / `webrtc.*` cleanly namespaced | Mapping table in versions.lock; migration plan when semconv expands |
| GenAI semconv | 10 % | Pinned revision; conformance validator in CI | Multi-vendor coverage (openai/anthropic/google) |
| WebRTC stats integration | 10 % | At least jitter, packet loss, RTT, playout delay surfaced; joined on `call.id` | Per-stat normalization; alert on outlier playout delay |
| Context propagation | 10 % | Browser → signaling → server all share `trace_id`; test with a headless browser | Edge-relay survivability tested; data-channel propagation documented |
| Redaction | 10 % | In-process redaction; collector audit as safety net; no raw PII in exported attrs | Scrub-stats attributes; per-regulation redaction profiles |
| Sampling | 5 % | Head-based + tail-based composed; oversample new deploys | Deterministic hash on session id; per-route rate |
| Collector pipeline | 5 % | Pinned collector; filter + redact + sample + export; metrics derivation | Signed export (where required); drift detectors over the pipeline itself |
| Metrics / dashboards | 10 % | Per-leg p50/p95 metrics derived; RED coverage | Composite "mouth-to-mouth" chart with per-leg breakdown |
| Governance ties | 10 % | NIST/OWASP/ATLAS hooks; redaction tied to consent | C2PA on signed exports; auditor-ready documentation |

Below 70 % is a rewrite. The two worst failures: (a) spans in different processes end up in different traces because context never propagated, breaking every harness in this module, and (b) raw user text winds up in exported attributes because redaction was downstream of export.

## 5. Common mistakes

- **One trace per call.** The subtree explodes; dashboards cannot graph; nothing is actionable.
- **Inventing keys in the GenAI namespace.** Dashboards and parsers from other teams/tools will not understand them. Namespace cleanly.
- **Hand-converting units in attributes.** The W3C stat says seconds; you wrote milliseconds; downstream consumer multiplies by 1000; you have a 1000× bug. Store raw; derive in the harness.
- **Context propagation only on HTTP headers.** WebRTC does not carry HTTP headers over the media plane; you must carry trace context in the signaling or application-level turn message.
- **No redaction, "we'll filter in the backend."** Once an attribute leaves the trust boundary, it has leaked. Redact in-process.
- **No `gen_ai.response.model`.** You never notice when a vendor swaps the model under the same ID; your offline eval scores jump; nobody knows why.
- **Omitting `voice.turn.index`.** You cannot group spans into turns after the fact; every downstream harness will have to hack around it.
- **Spans with no end.** An async generator forgot to `end()` the span on exception. Every leg must `with tracer.start_as_current_span(...)` so the SDK closes it on error.
- **Sampling that keeps some legs and drops others.** Partial traces are worse than no trace; use consistent session-level sampling.
- **Collecting 100 % forever.** Cost explodes; nothing is actionable. Head-sample + tail-keep-exceptions is the production recipe.
- **Mixing span events and spans for "first X."** Pick events. Zero-duration spans look wrong on every UI.
- **Re-using `webrtc.*` keys with different semantics in the server than in the client.** Namespace is only useful if it has one meaning.

## 6. References

Standards and specifications:

- OpenTelemetry Specification — `https://opentelemetry.io/docs/specs/`
- OpenTelemetry Trace Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- OpenTelemetry GenAI Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/gen-ai/`
- W3C Trace Context — `https://www.w3.org/TR/trace-context/`
- W3C WebRTC — `https://www.w3.org/TR/webrtc/`
- W3C WebRTC Statistics API — `https://www.w3.org/TR/webrtc-stats/`

OpenTelemetry components:

- OpenTelemetry Python — `https://opentelemetry.io/docs/languages/python/`
- OpenTelemetry JavaScript (Web) — `https://opentelemetry.io/docs/languages/js/`
- OpenTelemetry Collector — `https://opentelemetry.io/docs/collector/`
- OTLP protocol — `https://opentelemetry.io/docs/specs/otlp/`

Backends and tooling (examples; pin versions):

- Grafana Tempo — `https://grafana.com/docs/tempo/`
- Jaeger — `https://www.jaegertracing.io/docs/`
- Prometheus — `https://prometheus.io/docs/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- C2PA Specification — `https://c2pa.org/specifications/specifications/2.1/`

Related exercises in this module:

- exercise-01 — ASR eval (reads `stt.*` spans and timings)
- exercise-02 — TTS eval (reads `tts.*` and proxy-MOS back-fill attribute)
- exercise-03 — Conversational eval (reads the anchors defined here)
- exercise-04 — Content eval + CI merge gate (reads `gen_ai.*` and `voice.safety.*`)
- exercise-05 — Online eval (reads everything above and layers drift detectors on top)

Related modules:

- mod-108 — Safety / compliance / voice (redaction, consent, C2PA-signed exports)
- mod-109 — Latency architecture (`t₀` / `t₁` anchors; per-leg budget targets)
- mod-110 — Multimodal input (event-stream schema aligns with the attribute vocabulary here)
- mod-111 — Orchestration (tool-call span conventions)

Source-policy note. OpenTelemetry semantic conventions — especially the GenAI namespace — are evolving; attribute names in this document may need to be adjusted to match the revision you pin in `versions.lock`. Always resolve the links above rather than treating this document as authoritative on current field names.
