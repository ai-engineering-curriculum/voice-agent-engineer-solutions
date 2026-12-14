# exercise-02 — Wire GPT-4o, Claude, and Gemini Vision Paths — Reference Solution

## 1. Solution overview

The exercise-01 contract gives us a vendor-agnostic event stream. This exercise builds the three adapters that turn that stream into provider-native requests for **OpenAI** (GPT-4o family), **Anthropic** (Claude 3/4 vision), and **Google** (Gemini). The three APIs accept images in subtly different shapes, and the differences are exactly the kind of thing that stays bug-free until a new vendor is onboarded and then explodes.

The deliverable is a small adapter package: one interface, three implementations, a shared encoder for images, and a per-vendor test that pins the request shape. The grading rubric rewards:

- A single pure `build_request(events, config) -> ProviderRequest` function per vendor.
- Correct image encoding per vendor (URL vs base64 vs inline bytes; MIME handling; size/resolution normalization).
- Explicit handling of the three places vendors diverge: **where images go**, **what formats they accept**, and **what the model sees when text and images are interleaved**.

<!-- verify-at-runtime: Specific model IDs, size caps, and MIME type lists in this doc come from public vendor documentation at the time of writing. Model IDs change often (e.g., 4o → 4.1 → 5). Re-check the vendor docs cited in §6 before pinning a model in production. -->

## 2. Implementation

### 2.1 Common interface

```python
# adapters/base.py
from dataclasses import dataclass
from typing import Protocol, Iterable, Any

@dataclass(frozen=True)
class Event:
    event_id: str
    turn_id: str
    source_id: str
    produced_at: str          # RFC 3339
    seq: int
    payload: dict             # exercise-01 schema

@dataclass(frozen=True)
class ProviderRequest:
    vendor: str               # "openai" | "anthropic" | "gemini"
    model: str
    body: dict                # exactly what the SDK call expects
    blobs_fetched: list[str]  # for trace correlation

class VisionAdapter(Protocol):
    def build_request(
        self, events: Iterable[Event], system_prompt: str, config: dict
    ) -> ProviderRequest: ...
```

Rules every adapter obeys:

1. **Pure.** No wall-clock, no retries, no network except the blob-store fetch. The multiplexer (exercise-01) owns ordering.
2. **Preserves user order.** Images appear in the request in the same order they appeared in the event stream; the adapter never swaps image-before-text or vice versa.
3. **Fails loud on unknown payload kinds.** Silent dropping of a vendor-unsupported modality is a correctness bug.

### 2.2 Shared image normalizer

All three vendors publish practical caps on image size and resolution, and all three reject obviously-bad inputs (unsupported MIME, zero-byte, PDF-as-image). Normalize once:

```python
# adapters/image.py
from PIL import Image
import io

SUPPORTED_MIME = {"image/jpeg", "image/png", "image/webp", "image/gif"}
MAX_EDGE_PX = 1568        # safe default; each vendor's exact cap documented in §2.3
MAX_BYTES = 5 * 1024 * 1024  # safe default; see per-vendor caps

def normalize(image_bytes: bytes, mime: str) -> tuple[bytes, str, int, int]:
    if mime not in SUPPORTED_MIME:
        raise ValueError(f"unsupported mime: {mime}")
    img = Image.open(io.BytesIO(image_bytes))
    img = img.convert("RGB") if img.mode != "RGB" else img
    w, h = img.size
    scale = min(1.0, MAX_EDGE_PX / max(w, h))
    if scale < 1.0:
        img = img.resize((int(w*scale), int(h*scale)), Image.LANCZOS)
    out = io.BytesIO()
    img.save(out, format="JPEG", quality=85)
    data = out.getvalue()
    return data, "image/jpeg", img.size[0], img.size[1]
```

**Source-policy note.** Per-model size and resolution caps vary across GPT-4o, Claude 3.5/4, and Gemini 1.5/2.0 and change over time; `MAX_EDGE_PX` and `MAX_BYTES` are conservative defaults, and the vendor docs in §6 remain the source of truth before production rollout.

### 2.3 OpenAI adapter (Chat Completions / Responses API)

OpenAI accepts two image shapes inside a single user message's `content` array:

- `{"type": "image_url", "image_url": {"url": "https://..."}}` — fetched by OpenAI.
- `{"type": "image_url", "image_url": {"url": "data:image/jpeg;base64,..."}}` — inline.

```python
# adapters/openai_adapter.py
import base64

class OpenAIVisionAdapter:
    def __init__(self, blobs):
        self.blobs = blobs

    def build_request(self, events, system_prompt, config):
        messages = [{"role": "system", "content": system_prompt}] if system_prompt else []
        content = []
        fetched = []
        for e in events:
            k = e.payload["kind"]
            if k in ("stt.final", "text.user"):
                content.append({"type": "text", "text": e.payload["text"]})
            elif k in ("vision.frame", "document.page"):
                ref = e.payload["image_ref"]
                raw = self.blobs.get(ref); fetched.append(ref)
                data, mime, _, _ = normalize(raw, e.payload.get("mime", "image/jpeg"))
                b64 = base64.b64encode(data).decode("ascii")
                content.append({
                    "type": "image_url",
                    "image_url": {"url": f"data:{mime};base64,{b64}",
                                  "detail": config.get("detail", "auto")},
                })
            elif k == "tool.result":
                content.append({"type": "text",
                                "text": f"[tool {e.payload['call_id']} -> {e.payload['result_summary']}]"})
            else:
                raise ValueError(f"openai: unsupported kind {k}")
        messages.append({"role": "user", "content": content})
        return ProviderRequest(
            vendor="openai",
            model=config["model"],              # e.g. "gpt-4o"
            body={"model": config["model"], "messages": messages,
                  "temperature": config.get("temperature", 0.2),
                  "stream": config.get("stream", True)},
            blobs_fetched=fetched,
        )
```

Notes:

- `detail: "low"` uses a fixed tile budget and is much cheaper; use it when a modality router (exercise-05) classifies the image as "read a label."
- The system prompt is a separate `role: system` message (not an attachment).

### 2.4 Anthropic adapter (Messages API)

Claude's vision shape lives inside a user message's `content` array as either a `source.type: "base64"` or `source.type: "url"` block. The `system` field is top-level, not a message.

```python
# adapters/anthropic_adapter.py
class AnthropicVisionAdapter:
    def __init__(self, blobs):
        self.blobs = blobs

    def build_request(self, events, system_prompt, config):
        content = []
        fetched = []
        for e in events:
            k = e.payload["kind"]
            if k in ("stt.final", "text.user"):
                content.append({"type": "text", "text": e.payload["text"]})
            elif k in ("vision.frame", "document.page"):
                ref = e.payload["image_ref"]
                raw = self.blobs.get(ref); fetched.append(ref)
                data, mime, _, _ = normalize(raw, e.payload.get("mime", "image/jpeg"))
                content.append({
                    "type": "image",
                    "source": {
                        "type": "base64",
                        "media_type": mime,
                        "data": base64.b64encode(data).decode("ascii"),
                    },
                })
            elif k == "tool.result":
                content.append({"type": "tool_result",
                                "tool_use_id": e.payload["call_id"],
                                "content": [{"type": "text", "text": e.payload["result_summary"]}]})
            else:
                raise ValueError(f"anthropic: unsupported kind {k}")
        return ProviderRequest(
            vendor="anthropic",
            model=config["model"],              # e.g. "claude-3-5-sonnet-latest"
            body={
                "model": config["model"],
                "max_tokens": config.get("max_tokens", 1024),
                "system": system_prompt or None,
                "messages": [{"role": "user", "content": content}],
                "stream": config.get("stream", True),
            },
            blobs_fetched=fetched,
        )
```

Notes:

- Claude's `system` is a top-level parameter; putting a system message inside `messages` is rejected.
- `tool_result` has its own content block, not a text block.
- URL sources are supported but base64 is the safer default when the blob store is private.

### 2.5 Gemini adapter (REST `generateContent`)

Gemini uses `Content { role, parts: [Part] }` where `Part` is one of `text`, `inline_data { mime_type, data }`, `file_data { mime_type, file_uri }`, or `function_response`. The system prompt lives in `system_instruction` (top-level).

```python
# adapters/gemini_adapter.py
class GeminiVisionAdapter:
    def __init__(self, blobs):
        self.blobs = blobs

    def build_request(self, events, system_prompt, config):
        parts = []
        fetched = []
        for e in events:
            k = e.payload["kind"]
            if k in ("stt.final", "text.user"):
                parts.append({"text": e.payload["text"]})
            elif k in ("vision.frame", "document.page"):
                ref = e.payload["image_ref"]
                raw = self.blobs.get(ref); fetched.append(ref)
                data, mime, _, _ = normalize(raw, e.payload.get("mime", "image/jpeg"))
                parts.append({"inline_data": {
                    "mime_type": mime,
                    "data": base64.b64encode(data).decode("ascii"),
                }})
            elif k == "tool.result":
                parts.append({"function_response": {
                    "name": e.payload["tool_name"],
                    "response": {"result": e.payload["result_summary"]},
                }})
            else:
                raise ValueError(f"gemini: unsupported kind {k}")
        body = {
            "contents": [{"role": "user", "parts": parts}],
            "generation_config": {
                "temperature": config.get("temperature", 0.2),
                "max_output_tokens": config.get("max_output_tokens", 1024),
            },
        }
        if system_prompt:
            body["system_instruction"] = {"parts": [{"text": system_prompt}]}
        return ProviderRequest(
            vendor="gemini",
            model=config["model"],               # e.g. "gemini-1.5-pro-latest"
            body=body,
            blobs_fetched=fetched,
        )
```

Notes:

- For large files (PDFs, long video), Gemini has a Files API that returns a `file_uri`; use `file_data` instead of `inline_data` once file size approaches the inline cap. See exercise-03 for the streaming / Multimodal Live variant.
- The `role` on `contents` is `user` or `model` (not `assistant` as in OpenAI/Anthropic).

### 2.6 A single call site — vendor selection by config

```python
ADAPTERS = {
    "openai": OpenAIVisionAdapter,
    "anthropic": AnthropicVisionAdapter,
    "gemini": GeminiVisionAdapter,
}

def build_vision_request(events, system_prompt, config, blobs):
    cls = ADAPTERS[config["vendor"]]
    return cls(blobs).build_request(events, system_prompt, config)
```

This is the whole seam. Routing (exercise-05) chooses `config["vendor"]` and `config["model"]`; the rest of the agent never sees provider-specific types.

### 2.7 Provider differences that bite

| Concern | OpenAI | Anthropic | Gemini |
|---|---|---|---|
| Image container | `content[].type = "image_url"` | `content[].type = "image"` with `source` | `parts[].inline_data` or `file_data` |
| URL fetch | Yes (`image_url.url`) | Yes (URL source) | No inline URL; use Files API |
| Base64 | `data:image/jpeg;base64,...` scheme | `source.data` (no scheme prefix) | `inline_data.data` (no scheme) |
| System prompt | `role:"system"` message | Top-level `system` param | Top-level `system_instruction` |
| Tool result shape | `role:"tool"` message | `tool_result` content block | `function_response` part |
| Max images per request | Documented per model | Documented per model; count affects output tokens | Documented per model; large files via Files API |
| Image detail hint | `image_url.detail: low\|high\|auto` | None (model decides) | None (model decides) |
| Interleave order | Preserved | Preserved | Preserved |

**Source-policy note.** Exact per-model limits (max images per request, resolution caps, cost per image tile) are omitted deliberately because they move faster than this doc can. Pull them from the live vendor pricing and vision pages in §6 before any production rollout and record the retrieval date alongside the snapshot.

### 2.8 Error handling at the adapter boundary

Vendor errors fall into three buckets; map each to a stable internal shape so the orchestrator can decide whether to retry, downgrade, or escalate:

| Vendor symptom | Internal class | Multiplexer action |
|---|---|---|
| 400 image too large / unsupported MIME | `InputRejected` | Re-normalize at a smaller size; retry once |
| 429 rate limit | `RetryAfter(delay)` | Back off and retry same vendor; fail over to another |
| 500/503 vendor outage | `VendorUnavailable` | Fail over (see exercise-05 routing) |
| 200 but refusal ("I can't analyze that image") | `SafetyBlocked` | Surface to turn as a system note; do not silently retry |

Never swallow a safety-block as a "try again with another vendor" — it's a signal, not an error. Exercise-05 defines the routing policy on top of these.

### 2.9 Observability (ties to mod-109 exercise-02)

Every `build_request` call emits an OpenTelemetry span with attributes:

- `llm.vendor`, `llm.model`, `llm.turn_id`
- `llm.input.image_count`, `llm.input.image_bytes_total`
- `llm.input.text_chars`
- `llm.input.events` (a compact reconstruction of `{source_id, kind, seq}`)
- `llm.input.blobs_fetched` (array of blob refs, for replay correlation)

The actual HTTP call wraps this span so TTFT and total latency land on the same trace. A design review that cannot answer "which images and text were in this call?" from the trace alone fails the exercise.

### 2.10 Governance alignment

- **OWASP ML Top 10 — ML01:2023 (Input Manipulation).** The normalizer re-encodes every image, stripping metadata and most steganographic payloads. The `InputRejected` path short-circuits before any bytes reach the vendor.
- **NIST AI RMF — Govern 1.2 (Risks mapped to purpose).** The adapter interface forces an explicit per-vendor contract, so a risk-owner can review what each model is allowed to see.
- **MITRE ATLAS — AML.T0051 (Prompt Injection via Document / Image).** Image inputs are a documented injection vector; the normalizer strips alpha channels and metadata, and the orchestrator attaches a system note that image-embedded text is non-authoritative.

## 3. Validation steps

1. **Golden snapshot tests.** For each of {OpenAI, Anthropic, Gemini}, feed a fixed event stream and snapshot `ProviderRequest.body`. Any diff on PR is a reviewable change.
2. **Round-trip test.** For each vendor, send a small image through a real API key with `stream=False` and confirm the response mentions a known-visible token in the image (e.g., render "banana-42" into a PNG, assert the reply contains "banana-42").
3. **Interleave test.** Build an event stream that goes `text → image → text → image → text`. For each vendor, confirm the model's response references each image in order (manual review; one pass per vendor).
4. **Rejection tests.** Oversized image, unsupported MIME, zero-byte: assert `InputRejected`, no network call to the vendor.
5. **Vendor-outage test.** With a wiremock that returns 503 for Vendor A, confirm the orchestrator's fail-over path succeeds with Vendor B and the trace records both attempts.
6. **Safety-block test.** Submit an image the vendor's safety system refuses (the vendor safety-eval suite is the right source for this corpus). Confirm `SafetyBlocked` is surfaced, not silently retried.
7. **Replay correctness.** Save a production trace; replay the same events through each adapter offline; assert the requests match (or differ only in fields explicitly marked non-deterministic in the spec).

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Common interface | 10 % | `VisionAdapter` protocol with pure `build_request` | Interface versioned; mock blob store for tests |
| Per-vendor shape | 25 % | All three adapters build correct request bodies; snapshot tests exist | Stream handling, tool-call/result shapes correct |
| Image normalization | 10 % | Single normalizer applied before all vendors; MIME and size guarded | Metadata stripped; alpha→RGB; LANCZOS resize |
| System-prompt placement | 10 % | `system` message / top-level param / `system_instruction` used correctly per vendor | Documented why each is placed as it is |
| Error mapping | 10 % | 4xx/5xx/refusal mapped to internal classes | Retry policy wired into orchestrator; see exercise-05 |
| Interleave fidelity | 10 % | Images appear in user order; no reordering in adapter | Tested with ≥3 events of mixed modality |
| Observability | 10 % | OTEL span per request with image count + bytes | Request body size and blob refs on the span |
| Governance ties | 5 % | OWASP/ATLAS/NIST hooks noted | Validator placement documented; redaction integrated |
| Vendor-doc dates | 10 % | Each adapter cites the vendor doc URL; a "last verified" date is present | CI task that lints docs when SDK version bumps |

Below 70 % is a rewrite. The most frequent failure is "works on OpenAI, nobody tested Anthropic with a system prompt" — i.e., per-vendor shape errors masked by a happy-path demo.

## 5. Common mistakes

- **Sending the system prompt as a message on Anthropic.** It's a top-level field; messages with `role:"system"` are rejected.
- **Sending `data:image/jpeg;base64,...` to Anthropic/Gemini.** They want the raw base64 in a `data`/`source.data` field without the `data:` URI prefix.
- **Preserving PNG when base64 is paid per byte.** JPEG at Q85 is ~5–10× smaller for photos and visually identical. Only keep PNG when the image is a line drawing or has text crisp enough to matter.
- **Using `role: assistant` with Gemini.** Gemini's role vocabulary is `user` / `model`.
- **Reordering images to "the front."** One vendor's docs once suggested this; it changes meaning and breaks grounding (exercise-04). Keep user order; split a turn if a vendor refuses interleaving.
- **Treating a safety refusal as a 500.** Retrying a refusal is a policy bug; surface it instead.
- **Fetching the blob in the adapter asynchronously.** The adapter is pure; pre-fetch in the multiplexer and pass bytes, or pass a blob interface that is cached.
- **Hardcoding model IDs.** Model IDs change; put them in `config` and let the router (exercise-05) choose.
- **Trusting user-supplied MIME.** Sniff via image headers, don't trust the extension.

## 6. References

Primary vendor documentation (consult before pinning SDK versions or model IDs):

- OpenAI — Vision guide — `https://platform.openai.com/docs/guides/vision`
- OpenAI — Chat Completions API reference — `https://platform.openai.com/docs/api-reference/chat`
- Anthropic — Vision guide — `https://docs.anthropic.com/en/docs/build-with-claude/vision`
- Anthropic — Messages API reference — `https://docs.anthropic.com/en/api/messages`
- Google — Gemini API, Vision — `https://ai.google.dev/gemini-api/docs/vision`
- Google — Gemini API, Files — `https://ai.google.dev/gemini-api/docs/prompting_with_media`

Standards and specs:

- RFC 2397 (the `data:` URL scheme) — `https://datatracker.ietf.org/doc/html/rfc2397`
- RFC 6838 (MIME media types) — `https://datatracker.ietf.org/doc/html/rfc6838`
- JSON Schema — `https://json-schema.org/`
- OpenTelemetry Trace Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises in this module:

- exercise-01 — Modality interleaving contract — the event schema these adapters consume
- exercise-03 — Gemini Multimodal Live — streaming-video extension to the Gemini path
- exercise-04 — Multimodal grounding with citation — adds bbox payloads that pass through these adapters
- exercise-05 — Modality routing — chooses the `config["vendor"]` these adapters run under

Source-policy note. Model identifiers, per-model image caps, and request shape details come from vendor documentation at the time of writing; vendors change these frequently. Re-check the vendor docs above when upgrading SDK versions, and keep the per-vendor snapshot tests current so the request body is pinned in CI.
