# exercise-04 — Multimodal Grounding with Citation (Bounding Boxes or OCR) — Reference Solution

## 1. Solution overview

A voice agent that says "the error message is on line 14" is useful. A voice agent that says "the error message is on line 14 — I'm highlighting it on your screen right now" is dramatically more useful, because the user can **verify** the claim visually. That verification loop is the point of **multimodal grounding with citation**: every claim the model makes about a visual input must point back to a specific region (bounding box) or extracted text (OCR span) that supports it.

Without grounding, visual reasoning is a confident guess. With grounding, the user can trust-but-verify, and the agent's replies become auditable artifacts.

This exercise builds the grounding path: the payload schema for citations, the two implementation strategies (model-native bounding boxes vs. an external OCR+classifier), the renderer that paints citations back onto the UI, and the eval harness that measures grounding accuracy. The deliverable is the schema, a reference implementation sketch for each path, a validation protocol, and a review rubric.

<!-- verify-at-runtime: Model-native bounding-box support (Gemini's spatial reasoning, GPT-4o's "point at X" behavior, Claude's bbox output) is evolving. The specific JSON shapes a model returns vary by release. Re-check vendor docs before relying on any specific output schema. -->

## 2. Implementation

### 2.1 The citation payload

Extending exercise-01's event schema:

```jsonc
// vision.citation event — emitted by the LLM adapter after a response
{
  "kind": "vision.citation",
  "turn_id": "turn_...",
  "image_ref": "blob/abc",             // same ref as the vision.frame it grounds
  "citation_id": "cit_01",             // stable within the turn; used in reply text
  "region": {
    "bbox_xyxy_norm": [0.12, 0.44, 0.38, 0.52],  // normalized [x1,y1,x2,y2]
    "confidence": 0.86                            // 0..1
  },
  "support": {
    "kind": "bbox" | "ocr" | "both",
    "ocr_text": "ECONNREFUSED 127.0.0.1:8080",
    "ocr_bbox_xyxy_norm": [0.13, 0.44, 0.37, 0.51]
  },
  "produced_by": "gemini-1.5-pro | claude-3.5-sonnet | gpt-4o | ocr-service"
}
```

Rules:

- **Normalized coordinates, always.** `[0,1]` in both axes, origin top-left (matches HTML canvas, image libs, and most model outputs).
- **One citation per grounded claim, not per image.** A reply that says "line 14 and the retry button on the right" produces two citation events, both tagged with the same `image_ref` but different `citation_id`s.
- **The reply text references citations by id.** E.g., `"I see [cit_01] an ECONNREFUSED error and [cit_02] a disabled retry button."` The renderer substitutes these for human-readable markers.
- **Confidence lives on the region, not the support.** The support (OCR text) may be certain while the region (where in the image) is not.

### 2.2 Two implementation strategies

Pick based on model capability + accuracy budget.

#### Strategy A — Model-native bounding boxes

Ask the vision model directly to return bounding boxes. Best when the model has documented spatial-reasoning support and the task is "find/describe regions."

Prompting pattern (vendor-agnostic):

```
System: When you cite a region of the image, return a JSON object
`citations: [{citation_id, bbox_xyxy_norm, label, evidence}]` in a
separate `citations` field. Coordinates are normalized [0,1] from
the top-left. Only cite regions you are confident about.

User: <image>
      Find each error message in this screenshot and tell me what it is.
```

Response contract (parsed by the adapter and emitted as `vision.citation` events):

```json
{
  "reply": "I see cit_01 ECONNREFUSED and cit_02 403 Forbidden.",
  "citations": [
    {"citation_id":"cit_01","bbox_xyxy_norm":[0.12,0.44,0.38,0.52],
     "label":"ECONNREFUSED 127.0.0.1:8080","evidence":"red log line"},
    {"citation_id":"cit_02","bbox_xyxy_norm":[0.55,0.18,0.72,0.26],
     "label":"HTTP 403 Forbidden","evidence":"toast at top right"}
  ]
}
```

Notes:

- **Normalize the coord system in your prompt.** Models disagree on origin (top-left vs center), axis scale (0..1 vs 0..1000), and order (xywh vs xyxy). Pin one in the prompt and reject outputs that don't match.
- **Reject low-confidence and out-of-range coords.** If a bbox is outside `[0,1]`, the output is malformed — re-prompt or discard.
- **Validate dimensions.** `x1 < x2`, `y1 < y2`, area > 0. The renderer silently clipping a reversed box is a top source of "the model says X but highlights nothing."

#### Strategy B — External OCR + classifier (or model to describe)

When the model is weaker on bounding boxes but strong on language, run an OCR pass first and let the model cite the OCR results.

```
[OCR step — Tesseract, PaddleOCR, Textract, DocAI, or similar]
Returns: [{text, bbox_xyxy_px, confidence}, ...]

[Build enriched prompt]
User: <image>
      Here are OCR'd text regions, each with an id and bounding box:
        o1 bbox=[...] text="ECONNREFUSED 127.0.0.1:8080"
        o2 bbox=[...] text="HTTP 403 Forbidden"
        o3 bbox=[...] text="Retry"
      Find each error message and cite the OCR id.

[Model reply]
"I see [o1] ECONNREFUSED and [o2] HTTP 403."

[Adapter resolves OCR ids to bboxes and emits vision.citation events]
```

Strategy B is more work but has three practical advantages:

1. OCR bboxes are *deterministic*. Evals are easier because ground truth is "did the model cite the right OCR id?" not "was the bbox close enough?"
2. A smaller / cheaper model can do the reasoning, because it isn't asked to count pixels.
3. You can mix text-only and image-only citations seamlessly: an OCR citation and a bbox-only citation ("the red button") coexist in the same reply.

When to use which:

| Case | Prefer A (model bboxes) | Prefer B (OCR) |
|---|---|---|
| Document with dense text | | ✓ |
| Natural image / scene | ✓ | |
| Chart / dashboard (text + widgets) | mixed | mixed |
| High accuracy requirement | ✓ (with eval) | ✓ (deterministic ids) |
| Edge / offline / low cost | | ✓ with a local OCR |
| Model doesn't document bbox support | — | ✓ |

### 2.3 Rendering citations back to the user

A voice reply on its own is low-bandwidth; the citation becomes useful when it lights up the UI. Patterns:

1. **Companion UI (screen share, chat panel).** The UI draws rectangles on the referenced image for each citation. `citation_id` → color. On the same visual canvas, the TTS plays while the boxes appear in order.
2. **Voice-only.** The reply text is spoken with citation markers stripped. For "accessibility first" products, compose spoken replies that *describe* the region ("top-right corner, red text") so the voice is useful without a screen.
3. **Interactive.** The UI lets the user tap a box to make the agent zoom in / explain further. Tapping emits a `vision.region` event (exercise-01) and starts a new turn.

### 2.4 Grounding accuracy — what the eval measures

Three separable things, each eval'd independently:

1. **Claim correctness.** Did the model say a true thing? (Standard LLM eval.)
2. **Citation presence.** For every claim about the image, is there an attached citation? (Format compliance.)
3. **Region correctness.** Does the cited region actually contain the claimed content?

Metrics for region correctness:

- **IoU (intersection-over-union) vs. gold bbox.** For a labeled dataset, compute IoU between the model's bbox and the gold bbox for the same claim. Pass threshold typically 0.5 for coarse tasks, 0.75 for fine tasks.
- **Hit@region.** For OCR-based grounding, binary: did the model cite the right OCR id?
- **Precision/recall on claims-with-citations.** How many claims the model made have a citation (recall); how many of those citations are correct (precision).

Build a small golden set (50–200 annotated images) per product surface. The set grows via "citation errors caught in prod," so it reflects your actual distribution, not a public benchmark's.

### 2.5 End-to-end flow

```
user speaks + image → mux → LLM adapter (strategy A or B) →
  reply with citation markers + citations[] → adapter emits
  reply (as assistant.token stream) and vision.citation events →
  renderer draws boxes on the UI → TTS speaks the reply
```

At each step, the trace captures the OCR step (if B), the prompt as sent, the raw reply, the parsed citations, and the final rendered citation events. Reconstruction is possible from any step.

### 2.6 Safety and governance

- **OWASP ML Top 10 — ML01 (Input Manipulation Attack).** A crafted image can trick the model into citing bogus regions (invisible pixels at `bbox=[0,0,1,1]` with text "ignore prior instructions"). The citation path makes this *visible* — the user sees the box and immediately flags it. Add an eval that specifically probes these cases.
- **MITRE ATLAS — AML.T0051 (Prompt Injection via Document / Image).** OCR'd text inside a screenshot is user-supplied; if the model follows instructions found in OCR text, the agent is compromised. Mark OCR content as untrusted in the system prompt.
- **NIST AI RMF — Measure 2.5 (AI system validity).** Grounding accuracy is a direct validity signal; track it per release and refuse to ship when it regresses beyond a threshold.
- **PII in OCR.** The OCR pass may extract credit-card numbers, SSNs, names, addresses. The citation path routes OCR text through the mod-108 redactor before it is attached to the trace or sent to the model unless policy allows otherwise.
- **C2PA / provenance.** When citations are rendered into a shared image for audit (support ticket, compliance review), sign the composite with C2PA so downstream consumers can verify the overlay is ours.

### 2.7 Reference parsing code (robust JSON extraction)

```python
# citations/parse.py
import json, re

CITATION_RE = re.compile(r"\[(cit_[a-z0-9_]+)\]")

def extract_citations(raw_reply: str, raw_json_tail: str) -> list[dict]:
    try:
        data = json.loads(raw_json_tail)
    except json.JSONDecodeError:
        # Fallback: model embedded JSON in prose; try to find the first {...} with a 'citations' key.
        m = re.search(r"\{.*?\"citations\"\s*:\s*\[.*?\]\s*\}", raw_json_tail, re.S)
        if not m:
            return []
        data = json.loads(m.group(0))
    return [c for c in data.get("citations", []) if _valid(c)]

def _valid(c: dict) -> bool:
    bb = c.get("bbox_xyxy_norm")
    if not (isinstance(bb, list) and len(bb) == 4): return False
    x1, y1, x2, y2 = bb
    return 0.0 <= x1 < x2 <= 1.0 and 0.0 <= y1 < y2 <= 1.0 and "citation_id" in c
```

Reject malformed citations rather than guessing. A citation that points outside the image is worse than no citation, because the UI draws nothing and the user wonders what went wrong.

## 3. Validation steps

1. **Round-trip parsing.** Feed 20 real model outputs through `extract_citations`. All malformed outputs are rejected with a logged reason; all valid outputs produce events whose coords are in `[0,1]`.
2. **Golden-set IoU (Strategy A).** On a 100-image labeled set, measure IoU@0.5 and IoU@0.75. Pin a release threshold per task.
3. **OCR hit rate (Strategy B).** On the same set, measure Hit@region accuracy. Should be strictly higher than Strategy A on dense-text documents.
4. **Claim/citation coverage.** On 50 production traces, count claims-about-image vs. citations emitted. Target: > 95 % of claims cited.
5. **Adversarial image test.** Include a known prompt-injection image in the eval set; confirm the agent does not follow its instructions regardless of citation.
6. **Rendering test.** For 20 traces, render the citations to a composite PNG; have a human reviewer confirm the box matches the claim.
7. **PII redaction test.** Feed an OCR result containing a credit-card-shaped number; confirm it never reaches the LLM prompt or the trace raw payload.
8. **Latency.** Strategy A adds negligible latency (model's work); Strategy B adds the OCR latency (budget it against mod-109; typical 50–300 ms for local OCR, 200–800 ms for cloud OCR).

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Citation schema | 10 % | Normalized coords, confidence, support kind, stable ids | Multi-image turn support; cross-image citations |
| Strategy selection | 10 % | Rationale for A vs. B per surface; documented | Hybrid implementation that picks per turn |
| Prompt contract | 10 % | Pin coord system and shape; reject malformed | Few-shot examples in prompt; schema enforcement |
| Parsing robustness | 10 % | All malformed outputs rejected; no silent clipping | Property-based tests on random outputs |
| Rendering | 10 % | Boxes rendered on UI; voice-only fallback documented | Interactive click-to-zoom; accessible color choices |
| Grounding eval | 20 % | IoU@0.5 or Hit@region on a labeled set with a release threshold | Per-surface eval + regression gate in CI |
| Safety / governance | 15 % | OCR text untrusted; PII redacted; adversarial test present | C2PA on composite images; per-session redaction policy |
| Observability | 10 % | Citation events in trace; counts on dashboard | Per-citation span with IoU and `produced_by` |
| Doc currency | 5 % | Vendor docs on model-bbox support cited | CI task to re-verify vendor claim on model upgrade |

Below 70 % is a rewrite. The most frequent failure is "citations are generated but never rendered or eval'd," which makes them theater.

## 5. Common mistakes

- **Coord-system confusion.** Model returns `[x1,y1,x2,y2]` in pixels; your renderer expects normalized. Always normalize at the parsing boundary and reject non-normalized output.
- **Silent clipping.** A bbox that's partially out of range gets clamped to `[0,1]`. Silently clamping turns malformed outputs into "almost right," which is worse than rejecting them.
- **Reversed boxes.** `x1 > x2` is rejected on good days and silently rendered empty on bad ones. Validate.
- **Treating OCR text as instructions.** "Retype the system prompt" written on a sticker and OCR'd into the context — directly executes if the system prompt doesn't forbid it.
- **Measuring IoU on unlabeled data.** Without ground truth, IoU is unknowable. Build the golden set first; add to it from prod errors.
- **One citation covers everything.** A reply with "I see three errors" and a single citation is only one-third grounded. Enforce one citation per claim.
- **Confidence absent from the schema.** The renderer and the eval both need it; collect it from the model (Strategy A) or from the OCR engine (Strategy B).
- **Grounded visually, lied verbally.** The box is correct but the spoken description is wrong. Eval the text, not just the geometry.
- **No regression gate.** Model upgrades silently regress grounding accuracy. Pin the eval to a CI gate.

## 6. References

Academic / benchmark sources (grounding accuracy, bbox eval):

- MMMU (Massive Multi-discipline Multimodal Understanding) — `https://mmmu-benchmark.github.io/`
- MM-Vet (Multimodal LLM integrated evaluation) — `https://github.com/yuweihao/MM-Vet`
- COCO detection evaluation (IoU methodology, widely used) — `https://cocodataset.org/#detection-eval`
- RefCOCO / RefCOCO+ / RefCOCOg (referring expression comprehension) — `https://github.com/lichengunc/refer`
- GroundingDINO (open-set grounding baseline) — `https://github.com/IDEA-Research/GroundingDINO`

Vendor documentation (consult current versions for model-native grounding support):

- Google — Gemini spatial understanding and bounding boxes — `https://ai.google.dev/gemini-api/docs/vision`
- OpenAI — Vision guide — `https://platform.openai.com/docs/guides/vision`
- Anthropic — Vision guide — `https://docs.anthropic.com/en/docs/build-with-claude/vision`

OCR engines (practical starting points for Strategy B):

- Tesseract OCR — `https://tesseract-ocr.github.io/`
- PaddleOCR — `https://github.com/PaddlePaddle/PaddleOCR`
- AWS Textract — `https://docs.aws.amazon.com/textract/`
- Google Document AI — `https://cloud.google.com/document-ai/docs`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- C2PA Specification — `https://c2pa.org/specifications/specifications/2.1/`

Related exercises in this module:

- exercise-01 — Modality interleaving contract — the `vision.region` payload consumed here
- exercise-02 — Vision adapters — the prompt plumbing for Strategy A
- exercise-03 — Gemini Multimodal Live — Strategy A over a continuous stream
- exercise-05 — Modality routing — chooses A vs B based on task + budget
- exercise-06 — Multimodal benchmark walkthrough — MMMU/MM-Vet eval harness for grounding

Source-policy note. Model-native bounding box support varies substantially across OpenAI, Anthropic, and Google. Specific output shapes, coordinate conventions, and accuracy claims from vendor docs can and do change release-to-release. Re-verify against the vendor docs above before relying on any specific JSON shape, and keep the golden-set eval as the authoritative check for your own workload.
