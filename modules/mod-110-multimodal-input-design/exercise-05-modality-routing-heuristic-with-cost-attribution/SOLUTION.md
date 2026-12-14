# exercise-05 — Modality Routing Heuristic with Cost Attribution — Reference Solution

## 1. Solution overview

Once the agent accepts vision, screen share, documents, and continuous video, the next question stops being "can we?" and becomes "which model, which modality, for which turn, at what cost?" A turn with a one-off screenshot and a short question should probably go to a cheap one-shot vision call. A turn that needs continuous attention to a user's screen should go to a Live session. A turn that is pure audio with no images at all should not pay a vision tax.

This exercise builds the **modality router**: a small deterministic function that classifies each turn and picks (vendor, model, modality strategy), plus the **cost attribution** pipeline that records what each turn actually spent so you can prove the router is doing its job.

The deliverable is a routing table, a classifier sketch, a cost-event schema, dashboards and alerts, and a review rubric. The grading rubric rewards:

- Heuristics that are **auditable** (the trace shows the route and the inputs that drove it).
- Cost events that are **per-turn, not per-session** (so you can attribute spend to features).
- Fallbacks that preserve user-visible behavior when a route is unavailable.

<!-- verify-at-runtime: Vendor pricing (per-input-token, per-image-tile, per-audio-minute, per-session-minute for Live) changes frequently. The example dollar numbers in §2 are illustrative, not authoritative. Pull current prices from the vendor pricing pages in §6 before using these numbers in a budget or budget alert. -->

## 2. Implementation

### 2.1 The routing decision — what we're choosing

For each turn, the router picks a **route**:

```
Route = {
  vendor:          "openai" | "anthropic" | "gemini" | "local",
  model:           "...",
  modality_mode:   "text_only" | "one_shot_vision" | "live_stream" | "doc_pipeline",
  grounding:       "none" | "model_bbox" | "ocr_plus_bbox",
  fallback:        <Route>?           // used if primary fails
}
```

- **text_only** — no images in this turn; skip the vision adapter, use a cheaper model.
- **one_shot_vision** — turn has ≤ K images; call the one-shot vision path (exercise-02).
- **live_stream** — turn is part of a continuous session that already has a Live socket open (exercise-03); route through it.
- **doc_pipeline** — a multi-page PDF or a screen capture of a dense document; route through OCR + retrieval instead of straight into the model.

### 2.2 Routing inputs

Features extracted from the event stream (exercise-01) without re-calling any model:

| Feature | How computed | Why it matters |
|---|---|---|
| `image_count` | count of `vision.frame`/`document.page` in the turn | Zero → text_only |
| `video_bytes_last_60s` | sum over the session, not the turn | Signals "continuous" vs "one-shot" |
| `session_has_live` | bool; is a Live session already open? | Bias toward Live if hot |
| `task_type` | from a lightweight intent classifier or the system prompt | Reading UI vs reading scene vs document QA |
| `doc_page_count` | from `document.page` events | > 3 pages → doc_pipeline |
| `text_density_estimate` | fast OCR word count on a downscaled crop | Document vs photo |
| `latency_budget_ms` | from the product config | Tight → cheaper fast model |
| `user_tier` | enterprise/pro/free | Allowed vendors, max monthly cost |
| `session_cost_so_far` | running total from cost events | Hitting a per-session cap |
| `recent_error_rate_vendor_X` | 1-minute rolling | Avoid broken vendor |

### 2.3 The routing table (worked heuristic)

```python
# routing/router.py
from dataclasses import dataclass

@dataclass
class RouteDecision:
    route: dict
    reasons: list[str]

def route(turn_features: dict, policy: dict) -> RouteDecision:
    r, why = {}, []

    # 1. Text-only shortcut.
    if turn_features["image_count"] == 0 and not turn_features["session_has_live"]:
        r = {
            "vendor": policy["text_default"]["vendor"],
            "model": policy["text_default"]["model"],
            "modality_mode": "text_only",
            "grounding": "none",
        }
        why.append("no images; using cheap text model")
        return RouteDecision(_fallback(r, policy), why)

    # 2. Continuous session.
    if turn_features["session_has_live"]:
        r = {
            "vendor": "gemini",
            "model": policy["live_default"]["model"],
            "modality_mode": "live_stream",
            "grounding": "model_bbox" if policy["allow_native_bbox"] else "ocr_plus_bbox",
        }
        why.append("live socket open; reuse session")
        return RouteDecision(_fallback(r, policy), why)

    # 3. Documents.
    if turn_features.get("doc_page_count", 0) > 3 or turn_features["text_density_estimate"] > 0.6:
        r = {
            "vendor": policy["doc_default"]["vendor"],
            "model": policy["doc_default"]["model"],
            "modality_mode": "doc_pipeline",
            "grounding": "ocr_plus_bbox",
        }
        why.append("dense document; routing through OCR pipeline")
        return RouteDecision(_fallback(r, policy), why)

    # 4. One-shot vision.
    task = turn_features.get("task_type", "general")
    if task in ("screenshot_debug", "ui_help") and policy["allow_native_bbox"]:
        r = {
            "vendor": "gemini",
            "model": policy["vision_default"]["model"],
            "modality_mode": "one_shot_vision",
            "grounding": "model_bbox",
        }
        why.append("ui task; model-native bbox preferred")
    elif task in ("read_text", "ocr_task"):
        r = {
            "vendor": policy["doc_default"]["vendor"],
            "model": policy["doc_default"]["model"],
            "modality_mode": "one_shot_vision",
            "grounding": "ocr_plus_bbox",
        }
        why.append("text-heavy; OCR + model citation")
    else:
        r = {
            "vendor": policy["vision_default"]["vendor"],
            "model": policy["vision_default"]["model"],
            "modality_mode": "one_shot_vision",
            "grounding": "none",
        }
        why.append("general vision; default vision model")

    # 5. Budget guard.
    if turn_features["session_cost_so_far"] > policy["session_cost_cap"]:
        r = _downgrade(r, policy)
        why.append("session cost cap hit; downgrading to cheaper model")

    return RouteDecision(_fallback(r, policy), why)
```

Three design choices worth defending:

1. **Deterministic feature → route table.** An alternative is "ask a small LLM which model to use." Attractive, but opaque and expensive. A lookup-table router is auditable, versionable, and A/B-testable.
2. **Session-level policy overrides turn-level.** If a Live session is already open, don't re-decide per turn — stay in the session unless the turn is far enough off-policy that leaving is cheaper.
3. **Fallback is part of the route, not of error handling.** The route carries its own fallback; the orchestrator just executes it on error. This keeps "the agent should degrade gracefully" out of the hot path.

### 2.4 Cost attribution

Every LLM call emits a `cost.event`:

```jsonc
{
  "event_id": "cst_...",
  "turn_id":  "turn_...",
  "session_id": "sess_...",
  "vendor": "gemini",
  "model":  "gemini-1.5-pro-latest",
  "modality_mode": "one_shot_vision",
  "produced_at": "2026-12-13T19:02:36.590Z",
  "inputs": {
    "text_tokens": 1240,
    "image_tiles": 6,
    "audio_seconds": 0.0,
    "live_session_seconds": 0.0
  },
  "outputs": {
    "text_tokens": 318,
    "audio_seconds": 0.0
  },
  "unit_prices": {
    "text_input_per_1k": 0.0025,       // from pricing snapshot, versioned
    "text_output_per_1k": 0.01,
    "image_tile": 0.00032,
    "audio_input_per_s": 0.0,
    "audio_output_per_s": 0.0,
    "live_session_per_s": 0.0
  },
  "cost_usd": 0.00596,                 // computed, not sent by vendor
  "price_snapshot_id": "ps_2026_12_01"
}
```

Rules:

- **Prices are a snapshot artifact, not a live lookup.** Save the pricing table as a versioned JSON document (`pricing/ps_2026_12_01.json`) with vendor doc URLs and a "last verified" date. The cost event references the snapshot id; dashboards can re-price historical events against a new snapshot for a what-if analysis.
- **Image-tile counting is vendor-specific.** OpenAI documents a tile model for its image inputs; Gemini and Anthropic use different notions (e.g., token-equivalents). Each vendor adapter emits the vendor-native unit (tiles / tokens / seconds) and the cost calculator consults the snapshot.
- **Live sessions bill per time, not per message.** Attribute the session's wall-clock cost across turns proportionally (either by audio-seconds per turn, or by frames-sent per turn — pick one and document it).
- **One event per LLM call, not per adapter call.** A tool round in exercise-03 that triggers two model generations produces two cost events, both tagged with the same `turn_id`.

**Source-policy note.** Unit prices and billing rules (image tiles vs tokens, Live per-second vs per-message, prompt-caching discounts) are intentionally not quoted inline — they change too fast. Pull the current numbers from the vendor pricing pages in §6 when you author the first `pricing/ps_YYYY_MM_DD.json` snapshot, and record the retrieval URL plus date in the snapshot file.

### 2.5 Observability — dashboards that catch regressions

Per turn (OTEL span):

- `router.route` (vendor/model/modality)
- `router.reasons` (array; why that route was chosen)
- `router.fallback_used` (bool)

Per hour (metrics):

- `cost_usd.sum by {route, user_tier}` — who's paying for what.
- `route.rate by {modality_mode}` — did we just ship a change that doubled Live routing?
- `fallback.rate by {vendor}` — vendor is erroring; do we need to switch primary.
- `cost_per_successful_turn by {task_type}` — unit economics by product surface.

Alerts:

- `cost_usd / active_user / hour` exceeds a tier-specific threshold → page.
- `fallback.rate` > 10 % sustained over 15 min → warn.
- `route.rate(live_stream)` jumps > 2× day-over-day without a known rollout → warn (someone is misusing Live for one-shot turns).

### 2.6 A/B testing the router

Treat the routing table as a versioned policy. For a change:

1. Save `routing/policy_v4.json`.
2. Shadow-run: the router emits both v3's and v4's decision; the orchestrator executes v3's but records both.
3. Compare cost and (manually or via mod-112 eval) quality on the same traffic.
4. Promote when quality is non-regressing and cost shift matches the hypothesis.

Shadow runs cost CPU but no vendor $, because only the executed route calls the vendor.

### 2.7 Governance

- **NIST AI RMF — Manage 4.2 (Risk prioritization).** Routing chooses which risks a turn takes — a stronger model can see more; a weaker model is cheaper but may hallucinate. Document which tasks are routed to which tier and why.
- **OWASP ML Top 10 — ML08:2023 (Model Skewing).** A routing bug that systematically sends certain user groups to a weaker model is a fairness/skew risk. Add a fairness audit that checks route distribution by user attributes.
- **Cost as a safety signal.** A sudden jump in cost per user is often a **misuse signal** (a user script spamming images to get the agent to leak). Hook the cost dashboard to abuse detection.
- **Vendor data policies.** The router must respect the user's "do not send to vendor X" setting (enterprise contracts, data-residency). Route decisions that touch a disallowed vendor fall through to the fallback automatically.

## 3. Validation steps

1. **Unit tests for the table.** For each clause in the routing function, one test with feature-vector inputs and expected `route.modality_mode`.
2. **Shadow run.** Run the router on a day of production traces; compare current spend to counter-factual spend under the new policy. Diff > 10 % requires an explanation in the PR.
3. **Fallback test.** Mock vendor A returning 500; confirm the fallback runs, the trace records both attempts, and the cost events for both are emitted.
4. **Budget cap.** Simulate a session hitting `session_cost_cap`; confirm subsequent turns downgrade and the reason appears in `router.reasons`.
5. **Cost correctness.** For 100 real calls, hand-compute cost against the price snapshot and assert the recorded `cost_usd` matches to ±1 %.
6. **Session reuse.** A Live session is open; the next turn's features would otherwise route to `one_shot_vision`. Confirm the router keeps the session (unless a policy override says otherwise).
7. **Fairness check.** Join route decisions with any user attribute the product tracks for governance; confirm route distribution is explainable.
8. **Dashboard regression.** Push a routing change to staging; confirm the dashboards light up with the expected shift *before* promotion.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Routing table | 15 % | Deterministic function; reasons recorded; covers the four modality modes | Policy versioned; shadow-run workflow documented |
| Feature extraction | 10 % | Features computed from the event stream without extra LLM calls | Lightweight intent classifier for `task_type` |
| Fallback behavior | 10 % | Route carries fallback; orchestrator runs fallback on error | Fallback preserves modality (text→text, vision→vision) |
| Cost schema | 15 % | `cost.event` captured per LLM call with vendor-native input units + snapshot id | Attributes Live-session cost across turns |
| Price snapshots | 10 % | Snapshot is a versioned artifact with vendor URLs + date | CI check that snapshot is < 60 days old |
| Observability | 15 % | Router span + hourly metrics + at least one cost alert | Dashboards include route distribution and fallback rate |
| Budget guards | 10 % | Session cost cap triggers downgrade with recorded reason | Per-user daily cap integrated with abuse signals |
| Governance ties | 10 % | Vendor-allow-list enforced; fairness audit present | NIST/OWASP/ATLAS hooks called out in code comments |
| Doc currency | 5 % | Pricing snapshot references current vendor pages | Automated pricing refresh job |

Below 70 % is a rewrite. The two most frequent failures are (a) cost computed from vendor-returned "usage" blobs without a snapshot, so costs cannot be re-priced historically, and (b) a router that conflates "which model" with "which modality," which collapses the policy surface.

## 5. Common mistakes

- **Letting the LLM choose the model.** Clever; opaque; expensive. Use features + a table.
- **Per-session cost only.** Hides per-feature spend. Attribute per turn.
- **Vendor `usage` as the only cost source.** Vendor-reported tokens are great for correctness, but you still need unit prices from a snapshot to compute dollars.
- **Falling back silently.** The route's fallback must be surfaced in the trace. "Everything still worked" with a 20 % stealth downgrade in quality is worse than a visible error.
- **No price snapshot.** Vendor raises price; historical dashboards no longer match reality. Snapshots make reprice-what-if trivial.
- **Routing bug that over-selects Live.** Live is per-second billing; a mis-rolled policy can 10× cost in a day. Dashboard alert on `route.rate(live_stream)` jumps.
- **Routing bug that under-selects Live.** Users on a continuous task now hit a one-shot path and the quality plummets. The quality eval (mod-112) must gate the policy promotion.
- **Ignoring user tier in the cap.** Free tier uses as much as pro tier until the cap hits. Caps are tier-aware.
- **Treating OCR routing as "same as vision."** Document QA benefits from retrieval and smaller context; forcing it through the one-shot vision path blows context and often hallucinates.
- **No fairness audit.** The policy that was neutral in review may not be neutral in deployment. Audit the actual route distribution.

## 6. References

Vendor pricing (snapshot source; verify before use):

- OpenAI — Pricing — `https://openai.com/api/pricing/`
- Anthropic — Pricing — `https://www.anthropic.com/pricing`
- Google — Gemini API pricing — `https://ai.google.dev/pricing`

Vendor usage & token reporting (consult for unit semantics):

- OpenAI — Usage API — `https://platform.openai.com/docs/api-reference/usage`
- Anthropic — Usage returned on Messages — `https://docs.anthropic.com/en/api/messages`
- Google — Gemini usage and quotas — `https://ai.google.dev/gemini-api/docs/quota`

Observability:

- OpenTelemetry Trace Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- OpenTelemetry Metrics — `https://opentelemetry.io/docs/specs/otel/metrics/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises:

- exercise-01 — Modality interleaving contract — source of the features used here
- exercise-02 — Vision adapters — the one-shot_vision execution path
- exercise-03 — Gemini Multimodal Live — the live_stream execution path
- exercise-04 — Grounding with citations — the `grounding` field consumed here
- exercise-06 — Multimodal benchmark walkthrough — quality signal that gates router changes
- mod-109 ex-05 — Latency budget CI gate — a sibling gate, cost's counterpart

Source-policy note. Dollar numbers, image-tile models, and Live per-second billing details come from vendor pricing pages at a point in time and change frequently. Keep the price snapshot JSON in the repo versioned, and treat any dollar number in this doc as illustrative unless it carries a recent snapshot id.
