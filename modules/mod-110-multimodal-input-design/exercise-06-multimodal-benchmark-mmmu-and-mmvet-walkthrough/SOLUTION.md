# exercise-06 — Multimodal Benchmark Walkthrough — MMMU, MM-Vet, Grounding Accuracy — Reference Solution

## 1. Solution overview

The three preceding exercises built the vision path (02), the streaming path (03), the grounding path (04), and the router (05). This one closes the loop: a **reproducible eval harness** that measures whether any of it is actually working. Specifically, we walk through two public benchmarks and one locally-defined grounding eval:

1. **MMMU** — Massive Multi-discipline Multimodal Understanding — multiple-choice/open questions across college-subject images; measures broad vision+text reasoning.
2. **MM-Vet** — Multimodal LLM Vet — probes six "integrated capabilities" (recognition, OCR, knowledge, language generation, spatial awareness, math) with open-ended answers and a model-graded rubric.
3. **Grounding accuracy** (from exercise-04) — IoU or Hit@region against a locally-labeled golden set.

The deliverable is a harness that: downloads the public datasets correctly, runs each candidate route (from exercise-05) against them, computes the standard metrics using the benchmark's authoritative protocol, emits reports, and pins a CI regression gate. Grading rewards fidelity to the benchmark's published protocol over any "clever" shortcut that produces a higher-looking number.

<!-- verify-at-runtime: MMMU and MM-Vet scoring protocols, released data splits, and official eval scripts have evolved. Use the latest `main` of their GitHub repos as the source of truth; do not rely on cached numbers in this doc. Where a specific number appears below, it is illustrative. -->

## 2. Implementation

### 2.1 Why these three, together

| Dimension | MMMU | MM-Vet | Local grounding |
|---|---|---|---|
| Task shape | Multiple-choice + open, by discipline | Open-ended, 6 capabilities | Point/box on in-domain image |
| Scoring | Exact-match / parsed | Model-graded rubric (GPT-4) | IoU or Hit@region vs. gold |
| Breadth | Very broad (art, business, health, science, …) | Narrow but mixed-capability | Narrow, domain-specific |
| What it catches | Does the model know the field? | Does it combine capabilities? | Can the agent *point* at the right thing? |
| Cost per run | High (many items; some by paid grader) | Medium (GPT-4 grader) | Low (local images, deterministic) |

Running all three gives orthogonal signals: MMMU detects a model that is broadly weaker; MM-Vet detects a model that is strong at individual skills but doesn't compose them; the local grounding set detects a product-surface regression even when public benchmarks are flat.

### 2.2 Dataset acquisition

Both benchmarks publish datasets on Hugging Face and/or a GitHub repository. For reproducibility:

- Pin commit SHAs (dataset repo + eval repo) in a `benchmarks/versions.lock` file.
- Verify checksums on download.
- Never edit items locally; filter via a list of ids if the full set is too large for a given CI budget.

```
benchmarks/
  versions.lock
  mmmu/
    data/       # downloaded + cached
    eval/       # cloned at the pinned SHA
  mmvet/
    data/
    eval/
  grounding/
    data/
```

Typical sizes vary by release — check the benchmark repos cited in §6 for current splits; MMMU in particular has `validation` and `test` splits with different evaluation protocols.

### 2.3 Running MMMU

MMMU's official repo publishes a `main_eval_only.py` (name may vary across releases) that expects a predictions file of the form:

```json
{
  "dev_math_<id>": {"answer": "C"},
  "dev_art_<id>":  {"answer": "The painting is..."},
  ...
}
```

Harness pseudocode:

```python
# bench/mmmu/run.py
from benchmarks.mmmu.eval import evaluate   # pinned SHA

def run(route, dataset_split):
    preds = {}
    for item in dataset_split:
        prompt = build_prompt(item)                  # MMMU prompt template
        raw = call_route(route, prompt, item.image)  # exercise-02 adapter
        preds[item.id] = {"answer": parse_answer(raw, item.answer_type)}
    results = evaluate(preds, dataset_split.ground_truth, split=dataset_split.name)
    return results   # { overall: ..., per_discipline: {...} }
```

Important details:

- **Prompt template matters.** MMMU releases a reference template; use it verbatim. Minor edits swing scores by several points and the comparison becomes invalid.
- **Multi-image items.** Several MMMU items have multiple images. The adapter must send all of them in the documented order.
- **Multiple-choice parsing.** The official evaluator expects a letter; reject malformed outputs rather than guessing. Keep the fail-to-parse rate as a separate metric — a route with a high parse-fail rate is being "penalized" fairly.
- **Zero-shot is the standard.** No few-shot examples in the user turn; any system/chat framing should match the published protocol.

### 2.4 Running MM-Vet

MM-Vet uses a GPT-4 (or compatible) grader with a rubric prompt. The official repo publishes the rubric and a scoring script that returns per-capability and overall numbers.

```python
# bench/mmvet/run.py
from benchmarks.mmvet.eval import grade   # pinned SHA

def run(route, dataset):
    preds = []
    for item in dataset:
        raw = call_route(route, item.prompt, item.image)
        preds.append({"id": item.id, "pred": raw})
    scores = grade(preds, grader_model="gpt-4-0613")  # version-pin the grader
    return scores   # { overall, rec, ocr, know, gen, spat, math }
```

Important details:

- **Pin the grader model and its version.** A different grader (or a different checkpoint of the same model) is a different ruler. The metric is "MM-Vet score under grader X on date Y"; drop any of those and the comparison is invalid.
- **Reserve grading budget.** The grader itself is a large-model call per item; a 218-item run at a mid-sized grader is non-trivial spend. Include grader cost in the exercise-05 cost schema under a `mode: "eval_grader"` route.
- **Save raw predictions.** The grader is non-deterministic; if a re-grade produces a different number, the raw predictions let you compare on a stable artifact.

### 2.5 Running the local grounding eval (from exercise-04)

```python
# bench/grounding/run.py
def run(route, images_with_gold):
    rows = []
    for item in images_with_gold:
        events = [vision_frame_event(item.image), text_event(item.question)]
        reply, citations = call_route_with_citations(route, events)
        for c in citations:
            gold = item.find_gold(c.citation_id or c.label)
            iou = _iou(c.bbox_xyxy_norm, gold.bbox_xyxy_norm) if gold else None
            rows.append({"item": item.id, "cit": c.citation_id, "iou": iou})
    return _summarize(rows)  # IoU@0.5, @0.75, hit-rate, miss-rate
```

Important details:

- **Golden set is specific to your product.** 50–200 images is enough to be sensitive; grow it from production errors.
- **Both strategies are evaluated.** Run model-native bbox (Strategy A from exercise-04) and OCR+citation (Strategy B) on the same set; routing (exercise-05) can be informed by the per-surface delta.
- **Track false confidence.** A citation at a bbox that contains nothing is worse than no citation; the harness records "hallucinated citations" as a separate metric.

### 2.6 Reporting

```
Report = {
  route:        <RouteDecision>,
  dataset_pins: {mmmu: sha, mmvet: sha, grounding: sha},
  grader:       {name, version},                      # MM-Vet
  mmmu:         {overall, per_discipline: {...}, parse_fail_rate},
  mmvet:        {overall, rec, ocr, know, gen, spat, math},
  grounding:    {iou_50, iou_75, hit_rate, hallucination_rate, by_surface: {...}},
  cost_usd:     ...,                                  # from exercise-05 cost events
  wall_clock_s: ...,
  timestamp:    ISO8601,
  harness_sha:  <git sha>
}
```

Store each report as `reports/<timestamp>-<route-hash>.json`; a simple dashboard reads the directory and plots trends.

### 2.7 Comparison protocol

- **Same split for every comparison.** Compare routes on the validation split only; hold the test split for release-candidate checks.
- **Paired statistical test, not just means.** A difference of 0.5 points between two models on MMMU may or may not be meaningful; run a bootstrap confidence interval (simple to implement; the benchmarks' own repos sometimes include this).
- **Report cost alongside quality.** A 1-point drop at 3× cost is worse than a 1-point gain at 1.5× cost. The report shows both; the decision log explains the trade.
- **Sign the artifact.** Attach a C2PA manifest to the report PNGs if you publish them externally, so downstream consumers can verify provenance (ties to mod-108 ex-05).

### 2.8 Common pitfalls when using public benchmarks

- **Training-set leakage.** If the vendor's model was trained on the benchmark's images (or a mirror of them), the score is inflated. Treat public-benchmark scores as a floor, not a ceiling; validate on your local grounding set, which is private.
- **Prompt drift.** A "simple" edit to the prompt template changes results. Keep the prompt in the harness and diff it in PRs.
- **Grader-model drift.** MM-Vet depends on the grader. Re-run periodically on a reference prediction set and check for grader drift; if drift is non-trivial, re-score the whole historical set with the new grader.
- **Statistical over-reading.** 218 items (MM-Vet) is not a lot; small differences are noise. Use CIs.
- **Mixing splits.** Using `test` for iteration kills the independence of the number you publish.

### 2.9 CI gate

Wire the harness as a nightly GitHub Actions job (or equivalent):

1. Run the current production route on the three benchmarks.
2. Compare to the pinned baseline recorded in `benchmarks/baselines/<route>.json`.
3. If any of these regress beyond the threshold, fail the job:
   - MMMU overall: < −1.0 point
   - MM-Vet overall: < −1.5 points
   - Grounding IoU@0.5: < −3.0 points
   - Hallucinated-citation rate: > +2.0 points absolute

Thresholds should be calibrated per route; a stronger route tolerates less regression. The CI job posts the report to the PR comment and blocks merge.

### 2.10 Governance alignment

- **NIST AI RMF — Measure 2.5 (AI system validity) and 2.7 (Model monitoring).** The eval harness *is* the validity measurement; the CI gate *is* the monitoring. Document the protocol so an auditor can reproduce it.
- **OWASP ML Top 10 — ML02:2023 (Data Poisoning) and ML07:2023 (Transfer-learning attack).** A benchmark score that moves without a known cause may be a signal that someone has poisoned the dataset or that a vendor swapped the model under the same name. Alert on unexplained movement, not only on regression.
- **MITRE ATLAS — AML.T0028 (Evade ML model).** Regressions on grounding / OCR can be caused by adversarial inputs in your grounding set; keep an "adversarial subset" scored separately.
- **Reproducibility.** Every report pins the dataset SHA, the harness SHA, the route config, and the grader (where applicable). A report that cannot be reproduced is not a measurement.

## 3. Validation steps

1. **Pin check.** Confirm `benchmarks/versions.lock` is up to date and the SHAs resolve on the public repos. CI fails if a pin is unreachable.
2. **Dry run.** Execute the harness on 5 items per dataset. Confirm the parse-fail rate is zero and the output report has all expected keys.
3. **Grader warm-up.** Run MM-Vet on a known reference prediction set; compare against the published number or the previous grader snapshot. ±1 point is expected drift; >3 points flags grader instability.
4. **Golden set round-trip.** For 10 grounding items, render the citations into a composite PNG; have a reviewer confirm the IoU numbers match visual intuition.
5. **Cost accounting.** Confirm the cost events from exercise-05 are emitted for every bench call; total matches the report's `cost_usd` to ±1 %.
6. **Reproducibility.** Re-run the harness twice on the same route + same dataset + same grader; the predictions file should be identical (modulo a documented non-determinism channel). Metric means should match to within grader variance.
7. **Regression gate dry run.** Introduce a deliberately-worse route (e.g., pin an older model) and confirm the CI gate fails.
8. **Cross-vendor smoke.** Run the harness on at least two vendors (exercise-02). Deltas look sane relative to vendors' own published numbers (within a few points).

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Dataset pinning | 10 % | SHAs locked; checksums verified; dataset version in report | Quarterly refresh job that bumps pins through PR |
| MMMU protocol fidelity | 15 % | Uses official prompt template + eval script; parse-fail rate tracked | Per-discipline subscores reported; CI diffs on template |
| MM-Vet protocol fidelity | 15 % | Grader model + version pinned; raw predictions saved | Periodic grader-drift check with a reference prediction set |
| Local grounding eval | 15 % | Golden set exists; IoU@0.5 + hit-rate + hallucination rate reported | Per-surface breakdown; grows from prod errors |
| Reporting | 10 % | Report schema includes all pins + cost + wall clock | Dashboard reads reports dir; trend lines for each metric |
| Comparison rigor | 10 % | Same split for comparisons; paired bootstrap or CI | Decision log entries for every route change |
| CI gate | 10 % | Nightly job; thresholds per metric; PR comment + block | Thresholds tuned per route; alerts on unexplained *gains* too |
| Governance ties | 10 % | NIST/OWASP/ATLAS hooks called out; reproducibility documented | Adversarial subset scored separately |
| Doc currency | 5 % | Benchmark repo URLs + pinned SHAs; grader version pinned | Automated refresh notifications |

Below 70 % is a rewrite. The two most frequent failures are (a) a harness that silently diverges from the official prompt template (scores become non-comparable) and (b) comparing routes across different splits or different grader versions.

## 5. Common mistakes

- **Comparing to a vendor's published score as if it were ground truth.** Vendors publish under their own setup; reproduce yourself to compare.
- **Using the test split for iteration.** Once it's used for iteration, it becomes an iteration surface and no longer measures generalization.
- **Dropping MM-Vet because the grader is expensive.** The budget is the cost of knowing whether your agent is working; log it, don't skip the metric.
- **Scoring without a parse-fail rate.** A route that outputs garbage 30 % of the time scores zero on those items; the headline number hides which problem you have.
- **Ignoring cost in the report.** A 1-point gain for 5× price is usually not worth it.
- **Not pinning the harness.** You improved the metric; later you improved the metric again. Were both real? Without pinning, you can't tell.
- **One number only.** "MMMU overall" hides per-discipline regressions. Report per-discipline; drill in on movers.
- **Model name reuse.** A vendor silently updates a model behind the same ID; your metric swings and no one knows why. Alert on unexplained movement.
- **Mixing golden set with ad-hoc screenshots.** The golden set is a measurement artifact; don't pollute it.
- **Running once per quarter.** Regressions found a quarter late are regressions shipped to users for a quarter. CI nightly is the minimum cadence.

## 6. References

Benchmarks:

- MMMU — `https://mmmu-benchmark.github.io/`
- MMMU GitHub (eval scripts, protocol) — `https://github.com/MMMU-Benchmark/MMMU`
- MM-Vet — `https://github.com/yuweihao/MM-Vet`
- MM-Vet paper — `https://arxiv.org/abs/2308.02490`

Related benchmarks that complement these three:

- POPE (hallucination probing) — `https://github.com/AoiDragon/POPE`
- HallusionBench — `https://github.com/tianyi-lab/HallusionBench`
- RefCOCO / RefCOCO+ / RefCOCOg (grounding) — `https://github.com/lichengunc/refer`
- COCO detection evaluation — `https://cocodataset.org/#detection-eval`

Vendor documentation (consult current versions):

- OpenAI — Vision guide — `https://platform.openai.com/docs/guides/vision`
- Anthropic — Vision guide — `https://docs.anthropic.com/en/docs/build-with-claude/vision`
- Google — Gemini API, Vision — `https://ai.google.dev/gemini-api/docs/vision`

Tooling for reproducible benchmarks:

- Hugging Face Datasets — `https://huggingface.co/docs/datasets/`
- EleutherAI lm-evaluation-harness (has multimodal task plugins for several VLMs) — `https://github.com/EleutherAI/lm-evaluation-harness`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- NIST AI RMF — Generative AI Profile — `https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-risk-management-framework-generative-artificial`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- C2PA Specification — `https://c2pa.org/specifications/specifications/2.1/`

Related exercises in this module:

- exercise-01 — Modality interleaving contract — the event stream the harness replays
- exercise-02 — Vision adapters — the routes under test
- exercise-03 — Gemini Multimodal Live — the streaming route under test (eval it separately on a trace replay)
- exercise-04 — Grounding with citations — the local grounding eval here consumes exercise-04's payloads
- exercise-05 — Modality routing — the signals here inform the router's A/B promotion

Source-policy note. Numeric thresholds in §2.9 (e.g., "MMMU < −1.0 point") are starting points, not authoritative gates; tune per route and per release cadence. Benchmark scoring protocols, dataset splits, and official eval scripts change; the GitHub repos cited in §6 are the source of truth, and nothing in this doc overrides them.
