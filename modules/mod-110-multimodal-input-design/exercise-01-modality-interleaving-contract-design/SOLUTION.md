# exercise-01 — Modality Interleaving Contract Design — Reference Solution

## 1. Solution overview

A voice agent that grows an "eye" (a camera stream, a screenshot, an uploaded PDF) stops being a sequence of utterances and becomes a *typed event stream*. Multiple producers (mic, VAD, STT partials, screen-capture, camera, file-upload, tool-result) emit messages into the same conversation, and the model, the tool runtime, and the TTS all read from that stream. Without a crisp **interleaving contract**, you get a different bug at every layer:

- The model sees `image → text → image` when the user actually did `text → image → text`.
- The STT final arrives *after* the screenshot that was supposed to disambiguate it.
- A barge-in cancels the LLM but not the video frame that's already in flight, so the next turn sees a stale image.
- Two providers (OpenAI, Anthropic, Gemini) each want the same inputs in subtly different orders, and the adapter layer silently reorders them per vendor.

This exercise is a **design doc**: specify the message schema, ordering guarantees, back-pressure rules, and cancellation semantics for a voice-agent turn that accepts audio *plus* one or more visual modalities. The deliverable is the schema, a worked example trace, and a rubric you can review future PRs against.

The grading rubric rewards getting the **invariants** right (monotonic time, stable modality ids, well-defined "turn" boundaries) over any specific field naming. Vendors change; invariants don't.

## 2. Implementation

### 2.1 The problem in one picture

```
┌──────────┐          ┌─────────────┐          ┌─────────┐
│ Mic      │──audio──▶│             │          │         │
│ VAD      │──events─▶│  Session    │──frames─▶│  LLM    │──tokens──▶ TTS
│ Camera   │──frames─▶│  Multiplexer│          │ adapter │
│ Screen   │──frames─▶│             │          │         │
│ Tool out │──events─▶│             │          └─────────┘
└──────────┘          └─────────────┘
```

Every arrow is a stream. The multiplexer's only job is to turn N streams into one **totally ordered** sequence of typed events that the LLM adapter can replay as a provider-native request.

### 2.2 The event schema

The contract has three layers: an **envelope** (always the same), a **payload** (one of a fixed set of variants), and **turn metadata** (what ties events together into a single LLM call).

```jsonc
// Envelope — every event carries this
{
  "event_id":     "evt_01HK...",         // ULID, monotonic per session
  "session_id":   "sess_...",            // stable for the whole call
  "turn_id":      "turn_...",            // see §2.4 for turn semantics
  "source_id":    "src_mic_01",          // stable per producer
  "modality":     "audio|image|video|text|tool",
  "produced_at":  "2026-12-13T19:02:33.418Z", // producer clock, RFC 3339
  "ingested_at":  "2026-12-13T19:02:33.502Z", // multiplexer clock
  "seq":          1337,                   // monotonic within source_id
  "causality":    ["evt_..."],            // explicit "happens-after" edges
  "payload":      { "kind": "...", ... }
}
```

Payload variants (minimal set):

| `payload.kind` | Required fields | Notes |
|---|---|---|
| `audio.chunk` | `pcm_ref` or `opus_ref`, `duration_ms` | Reference, not inline bytes — see §2.3 |
| `audio.vad` | `state: "speech"\|"silence"`, `confidence` | Edge events only |
| `audio.endpoint` | `commit: true`, `final_transcript_ref` | The EoU boundary |
| `stt.partial` | `text`, `is_stable` | Partials are discardable |
| `stt.final` | `text`, `alignment_ref?` | Must happen-after the matching `audio.endpoint` |
| `vision.frame` | `image_ref`, `w`, `h`, `source_id` | One per captured frame; see §2.6 for rate control |
| `vision.region` | `image_ref`, `bbox_xyxy`, `label?` | Grounded crop — see exercise-04 |
| `document.page` | `page_ref`, `page_number`, `ocr_text_ref?` | For uploaded PDFs/images |
| `tool.call` | `name`, `arguments`, `call_id` | Emitted by the LLM adapter |
| `tool.result` | `call_id`, `result_ref`, `status` | Correlated via `call_id` |
| `text.user` | `text` | Non-voice user text (chat) |
| `system.note` | `text` | Audit log entries |

### 2.3 Why "references," not inline bytes

The multiplexer's event stream is small and ordered; large blobs live in an append-only object store (S3, GCS, a local CAS). Each payload that would be large (audio chunk, image, document) carries a reference (`image_ref`, `pcm_ref`) rather than inline base64. The LLM adapter resolves refs lazily when it builds the provider request, so:

- Reordering events is cheap (we don't move megabytes).
- Observability spans (exercise-02 in mod-109) stay small.
- Retention, redaction, and C2PA signing (mod-108 ex-05) hook the blob store once, not every event.
- Vendor adapters encode refs however the SDK wants: OpenAI/Anthropic want base64 or https URLs; Gemini Live wants inline bytes on a WebSocket; see exercise-02 for the per-vendor mapping.

### 2.4 Turn semantics

A **turn** is "everything the user committed between two `audio.endpoint` events, plus any non-audio input whose `produced_at` fell inside that window." Concretely:

```
t₀ = prev audio.endpoint (or session start)
t₁ = current audio.endpoint

turn_T = { e in session_stream |
            t₀ < e.produced_at <= t₁
            AND e.modality != "assistant_reply" }
```

Rules the multiplexer enforces:

1. **A `vision.frame` belongs to the turn that was open when it was `produced_at`.** If the user pastes a screenshot mid-utterance, it joins the current turn; if they paste it after `audio.endpoint` but before the next audio starts, it opens a new turn with that image as the first event.
2. **Tool results always join the turn that issued the tool call**, even if they arrive much later. The adapter must be able to pair `tool.result` to `tool.call` by `call_id` across turn boundaries.
3. **`stt.final` is the turn's authoritative transcript.** Partials up to that point are dropped before the LLM is called. Keep partials for the trace log only.
4. **A turn with no `stt.final` and no `text.user` but at least one non-audio event is still a valid turn** (user pastes an image and says nothing). The adapter MUST handle this; many voice-only pipelines crash on an "empty transcript."

### 2.5 Ordering guarantees

The multiplexer provides three different orderings, each with a specific use:

| Ordering | Key | Who uses it |
|---|---|---|
| **Wall-clock** | `produced_at` | The LLM prompt; this is the order the user experienced |
| **Ingest** | `ingested_at` | The trace log; debugging dropped/duplicate events |
| **Causal** | `causality` DAG + Kahn sort | Replay for eval (exercise-06); tolerates out-of-order producers |

For the LLM, the adapter sorts by `produced_at` and breaks ties by `(source_id, seq)`. **It does not re-order by vendor preference.** If a vendor requires images to precede text, that is a vendor-adapter concern (duplicate the image reference in a system-level attachment block) — never re-order the user's events.

### 2.6 Back-pressure and frame-rate control

Video and screen share produce 15–60 frames per second. The LLM can read ~1 image per turn. Rules:

1. **Keyframe sampling.** The capture producer emits an event only when: (a) the inter-frame perceptual distance (SSIM or hash delta) exceeds a threshold, or (b) a fixed interval (e.g., 1 Hz) has elapsed, or (c) the VAD just reported `speech` (opportunistic capture at the start of a turn). This caps the multiplexer rate at ~1–2 Hz.
2. **Window.** The adapter keeps only the last N frames per `source_id` in the LLM context. Beyond N, older frames are either **dropped** (default) or **summarized** (vision-caption → text). The policy is per source: for a moving camera, drop; for a slide-share screen, summarize because the content is referenced later.
3. **Queue discipline.** If the downstream vendor is slow and events back up, the multiplexer drops oldest `vision.frame` events first, then `stt.partial`, then nothing else. Dropping audio chunks is a correctness bug; the audio path must have its own real-time buffer sized for the worst-case LLM TTFT.

### 2.7 Cancellation and barge-in

When the user barges in (mod-106 ex-03), the multiplexer MUST:

1. Mark the in-flight assistant turn `cancelled` with a reason code (`barge_in`).
2. Stop forwarding tokens to TTS.
3. Emit a `system.note` to the trace.
4. **Flush any `vision.frame` events that were buffered for the cancelled turn.** They do not carry over; the next turn re-captures.
5. For in-flight tool calls, the call is *not* cancelled (side effects may have happened). The result, when it arrives, is appended to the *cancelled* turn's trace and surfaced to the next turn as a `system.note` ("prior tool `send_email` completed after barge-in; acknowledge or correct").

### 2.8 Vendor adapter rules (what the contract hides from the vendor layer)

- The multiplexer never emits provider-native structures. `payload.kind` is our vocabulary; converting to OpenAI's `role:user, content:[{type:image_url,...}]` or Anthropic's `content:[{type:image,source:...}]` or Gemini's `Part(inline_data=...)` happens in the adapter.
- The adapter is pure: given the same event stream, it produces the same provider request. No wall-clock reads inside the adapter.
- Vendors that do not accept interleaved image/text (rare) are handled by **splitting** events into separate turns, never by re-ordering within a turn.
- Vendors that require a system prompt placement (e.g., system first for OpenAI; `system` top-level parameter for Anthropic; `system_instruction` for Gemini) consume `system.note` events only when explicitly tagged as `audience: "model"`; audit-only notes do not go to the model.

### 2.9 Worked trace

User scenario: speaks "What's wrong with this chart?" while pasting a PNG mid-sentence, agent thinks, calls an OCR tool, replies. Trace (abbreviated):

```
#   produced_at        source     kind              turn    notes
1   19:02:33.418Z      mic_01     audio.chunk       T1      ... (many)
2   19:02:33.902Z      vad_01     audio.vad         T1      speech
3   19:02:34.711Z      stt_01     stt.partial       T1      "what's wrong"
4   19:02:34.930Z      clip_01    vision.frame      T1      image_ref=blob/abc  <-- pasted image
5   19:02:35.441Z      stt_01     stt.partial       T1      "what's wrong with this chart"
6   19:02:35.880Z      vad_01     audio.vad         T1      silence
7   19:02:36.100Z      vad_01     audio.endpoint    T1      commit
8   19:02:36.183Z      stt_01     stt.final         T1      "What's wrong with this chart?"
9   19:02:36.210Z      llm       tool.call         T1      name=ocr call_id=c1 ref=blob/abc
10  19:02:36.690Z      tool_ocr   tool.result       T1      call_id=c1 result_ref=blob/def
11  19:02:36.811Z      llm        assistant.token   T1      "The y-axis..."
...
```

The LLM prompt built from this turn is (vendor-agnostic):

```
[user]
  image(blob/abc)
  text("What's wrong with this chart?")
[tool_call ocr(image=blob/abc) -> blob/def]
[tool_result from=ocr -> {"text": "Revenue ($M) ... 2021 ... 2026"}]
```

The image precedes the text because `produced_at` on event 4 precedes event 8; that is the order the user experienced and the order the model sees. The OCR result is appended because it's causally after the tool call.

### 2.10 Decision rationale — three choices worth defending

1. **Event stream with references, not a conversation-of-messages array.** Chat-style arrays (OpenAI `messages: []`) conflate "stored history" with "wire format." An event stream separates them: the stream is the truth; the chat array is a projection the adapter builds per vendor. This makes multi-vendor, replay, and partial recompute (exercise-04) tractable.
2. **`produced_at` as the single ordering key.** Alternatives: ingest-order (unstable across retries), causal-only (requires every producer to track dependencies). `produced_at` is simple and matches user experience. Cost: requires monotonic, trustable producer clocks. Add a drift-detector in the multiplexer and refuse events > 2 s in the future.
3. **References, not inline bytes.** Alternatives: inline base64 (simple, but every event is large). References need a CAS and retention policy but pay back on observability, replay, and redaction. For products that must support offline edge deployment (no object store), fall back to inline but keep the same event shape.

### 2.11 Threat and governance alignment

- **OWASP ML Top 10 — ML01:2023 Input Manipulation Attack.** Image payloads can carry adversarial content designed to flip the model's answer. The contract gates all `vision.frame` and `document.page` events through a validator (size cap, MIME check, optional safety classifier) *before* they reach the LLM adapter.
- **MITRE ATLAS — Reconnaissance (AML.TA0002) and ML Model Access (AML.TA0000).** Screen-share and camera inputs widen the attack surface; the contract records `source_id` and `ingested_at` so you can correlate suspicious captures with session metadata.
- **NIST AI RMF — Measure 2.7 (Human-AI configuration) and 3.2 (AI system security).** The explicit turn boundary makes it reviewable which inputs influenced which output; the trace is the artifact an auditor asks for.

## 3. Validation steps

1. **Schema linter.** Write a JSON Schema for the envelope and each payload variant. Validate every event the multiplexer emits. Any schema failure is a bug, never a warning.
2. **Property test — monotonicity.** For a random session of N events, `seq` per `source_id` is strictly increasing; `produced_at` per source is non-decreasing (with a 2 s drift tolerance).
3. **Property test — turn cover.** For any session, every non-system event belongs to exactly one turn.
4. **Golden replay.** Feed a recorded session into three vendor adapters (OpenAI, Anthropic, Gemini). Snapshot the resulting provider requests. A diff on re-run means the adapter leaked wall-clock state.
5. **Chaos test.** Inject a 500 ms delay on `vision.frame` events. The turn boundary MUST still respect `produced_at`, not arrival order.
6. **Barge-in test.** Mid-reply, inject a `audio.vad: speech`. The in-flight turn is marked cancelled; the next turn starts clean; no `vision.frame` from the cancelled turn appears in the next turn's prompt.
7. **Trace review.** For 10 real sessions, have a reviewer reconstruct "what did the user do?" from the trace alone. If they can't, the contract is under-specified.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Envelope schema defined | 10 % | All required fields present; types specified | Schema versioning + migration path |
| Payload variants enumerated | 15 % | Covers audio, STT, vision, document, tool, text, system | Includes less common events (speaker diarization, OCR region) |
| Ordering rules stated | 15 % | `produced_at` named as canonical; ties broken deterministically | Causal ordering option for replay; drift detection |
| Turn semantics explicit | 15 % | Clear `t₀`/`t₁` definition; vision frames assigned correctly | Handles tool results that straddle turn boundaries |
| Back-pressure policy | 10 % | Frame-rate cap + explicit drop priority (vision > partials > nothing) | Per-source window + summarization fallback |
| Cancellation semantics | 10 % | Barge-in flushes cancelled-turn vision frames; tool results surface as notes | Reason codes and trace emission for every cancellation |
| Vendor adapter boundary | 10 % | Adapter pure; no re-ordering across turns | Golden-replay tests across ≥2 vendors |
| Security / governance ties | 10 % | OWASP ML/ATLAS/NIST references with specific hooks | Validator placement + retention policy integrated |
| Worked trace | 5 % | At least one trace shown end-to-end with vendor mapping | Trace generated from a real test session |

Below 70 % is a rewrite. The two deadliest failures are (a) re-ordering events per vendor inside the adapter (silently changes meaning) and (b) treating turns as "whatever audio was in flight," which breaks all image-only turns.

## 5. Common mistakes

- **Inlining base64 in the event.** Works at 10 events/session; collapses at 10 000. Use references.
- **Using arrival order.** Any retry, out-of-order network, or slow capture pipeline breaks the "message order" interpretation. Always key on `produced_at` with a drift guard.
- **Conflating "chat history" with "event stream."** The chat history is a projection; it may be lossy. The stream is the truth, and the trace stores it.
- **Omitting `turn_id` from vision events.** Then a frame emitted between turns gets stapled onto the wrong one, or dropped, non-deterministically.
- **Letting the vendor adapter re-order.** A vendor's "images must go first" rule leaks into semantics. Keep the user's order; if a vendor refuses, split the turn or duplicate the attachment.
- **No barge-in flush of vision frames.** The next turn sees the stale screenshot; the user asks "what's that?" and the agent answers about something no longer on screen.
- **Treating `stt.partial` as authoritative.** Partials flip; only `stt.final` is a contract. Dropping partials from the LLM prompt is not optional.
- **One clock to rule them all.** Multiple producers = multiple clocks. Track and detect drift explicitly rather than pretending wall-clock is universal.
- **No schema versioning.** The first schema is wrong; the second schema is also wrong. Version from day one.

## 6. References

Primary official sources:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- RFC 3339 (date-time format) — `https://datatracker.ietf.org/doc/html/rfc3339`
- RFC 9562 (UUIDs) and the ULID spec — `https://datatracker.ietf.org/doc/html/rfc9562` ; `https://github.com/ulid/spec`
- JSON Schema — `https://json-schema.org/`
- OpenTelemetry Trace Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- W3C WebRTC — `https://www.w3.org/TR/webrtc/`

Vendor documentation for the adapter layer (consulted for mappings; implementation in exercise-02):

- OpenAI Platform — Vision guide — `https://platform.openai.com/docs/guides/vision`
- Anthropic Claude API — Vision — `https://docs.anthropic.com/en/docs/build-with-claude/vision`
- Google Gemini API — Vision / Multimodal Live — `https://ai.google.dev/gemini-api/docs/vision` ; `https://ai.google.dev/gemini-api/docs/live`

C2PA and content-provenance ties (used when emitting `document.page` from attestable sources):

- C2PA Specification — `https://c2pa.org/specifications/specifications/2.1/`

Related exercises in this module:

- exercise-02 — Wire GPT-4o, Claude, and Gemini vision paths — this contract's adapter targets
- exercise-03 — Gemini Multimodal Live — streaming-video extension of the vision path
- exercise-04 — Multimodal grounding with citation — adds `vision.region` and bbox payload semantics
- exercise-05 — Modality routing — consumes this schema for cost attribution

Source-policy note. This document specifies a contract; it does not quote vendor-specific latency or cost numbers. Vendor behaviors for image size caps, base64 vs URL payloads, and interleaving requirements change — re-check the vendor docs above when wiring exercise-02.
