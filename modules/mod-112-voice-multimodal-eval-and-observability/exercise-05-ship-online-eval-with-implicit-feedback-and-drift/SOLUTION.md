# exercise-05 — Ship Online Eval — Sampled Judges, Implicit Feedback, Drift Detection, Incident Back-Feed — Reference Solution

## 1. Solution overview

Offline eval (exercises 01–04) tells you whether a release is **shippable** against a frozen ruler. Online eval tells you whether what you shipped is **working on real users**. The two are not interchangeable. A system can pass every offline gate and still degrade in production because:

- real users ask questions the gold set never anticipated,
- the vendor silently swapped the model version behind the ID you call,
- a feature flag ramp changed the input distribution,
- a dependency (STT, TTS, a tool backend) regressed and nobody updated the offline fixture,
- your TTS voice started mispronouncing the new product name.

This exercise ships an **online eval plane** with four pillars:

1. **Sampled judges** — a low-sampling-rate LLM-as-judge (reusing exercise-04's rubric) applied to live traffic.
2. **Implicit feedback signals** — user behaviors that correlate with success/failure (re-asks, dropped calls, long silences, escalations) folded into a composite online quality score.
3. **Drift detection** — statistical monitors over the input distribution, model outputs, and quality signals that fire alerts *before* a user-visible regression lands on a dashboard.
4. **Incident back-feed** — a closed loop that turns a production incident into (a) a new gold-set item in exercise-01/02/03/04, (b) an adversarial case, and (c) a signed post-mortem.

The deliverable is: a sampling policy, a metric pipeline, a drift-detection worker, a feedback-collection schema, and a post-mortem workflow that updates the offline rulers so the next release gate catches the issue.

<!-- verify-at-runtime: NIST AI RMF, MITRE ATLAS, and the privacy-regulation landscape (GDPR, CCPA/CPRA, state biometric laws) evolve. Re-check §6 links before finalizing retention and consent choices. -->

## 2. Implementation

### 2.1 What "online eval" actually is

Offline eval: fixed inputs, fixed grader, single number per release.
Online eval: streaming inputs, continuous grader, time-series dashboards + alerts.

Three target shapes:

| Shape | Purpose | Typical cadence |
|---|---|---|
| **Streaming quality score** | Is the median experience holding steady? | 1-minute windows |
| **Drift alerts** | Did the input or output distribution change? | 5–15-minute windows |
| **Incident capture** | A specific case went wrong — capture it for back-feed | Event-driven |

### 2.2 Layout

```
online-eval/
  config/
    sampling.yaml            # rates per route, per surface, per language
    feedback_schema.json     # schema for implicit signals
    drift.yaml               # features to monitor; detector configs
    retention.yaml           # TTLs, redaction policy (ties mod-108 ex-02)
  pipeline/
    ingest.py                # consume OTel spans from exercise-06
    sample.py                # decide whether to grade
    judge_worker.py          # calls judge model (ex-04 rubric)
    signals.py               # implicit-feedback derivation
    drift.py                 # KS / PSI / MMD over features
  store/
    scores/                  # per-turn scores, redacted
    feedback/                # implicit signals
    drift/                   # detector outputs
    incidents/               # captured incidents + post-mortems
  dashboards/
    quality.md               # which charts matter and what they mean
  alerts/
    rules.yaml               # Prometheus/Grafana alert definitions
  backfeed/
    incident_to_gold.md      # SOP for converting incidents into offline items
```

### 2.3 Sampling policy

LLM-judge calls cost money and compute. You cannot grade every production turn. The policy answers: which turns get graded, at what rate, and why.

```yaml
# config/sampling.yaml
defaults:
  base_rate: 0.02                       # 2% of turns randomly
  per_language_min_rate: 0.01           # never below this for a supported language
  per_surface_min_rate: 0.01

boost_rules:                            # oversample important slices
  - when: route in ["billing","account_security"]
    rate: 0.10
  - when: feature_flags contains "new_tts_voice"
    rate: 0.20
  - when: user_consented_review == true
    rate: 0.30

guard_rails:
  max_daily_judge_cost_usd: 250
  max_daily_turn_count: 150000          # hard ceiling even if base_rate would exceed

anomaly_boost:                          # boost when drift detectors fire
  on_drift_fire:
    rate: 0.25
    duration_minutes: 60
```

Rules:

- **Stratified sampling by route and language.** Rare routes (edge payment flows) must have enough samples to be gradable.
- **Oversample new changes.** Any change (new model, new voice, new flag) gets a short-term boost rate.
- **Hard cost cap.** Judges can spiral; the gate has a daily budget and an admin-override only.
- **Consent-aware.** Replays and judge payloads touch content the user spoke. Rate and data must honor the consent artifact from mod-108 ex-04. Users who did not consent to review are never sampled.

### 2.4 The judge worker

Reuse exercise-04's rubric and judge model; this is the key discipline that keeps online and offline comparable.

```python
# pipeline/judge_worker.py
def grade_turn(turn):
    item   = synthesize_item_from_trace(turn)         # same shape as offline items
    result = judge.score(item, turn.assistant_text)   # same judge config as ex-04
    publish({
        "turn_id":   turn.id,
        "route":     turn.route,
        "language":  turn.language,
        "timestamp": turn.end_ts,
        "scores":    result,
        "judge":     {"model": JUDGE_MODEL_SNAPSHOT,
                      "template_sha": JUDGE_TEMPLATE_SHA,
                      "rubric_sha":   RUBRIC_SHA},
        "redacted":  True   # the payload used for judging was PII-scrubbed
    })
```

Rules:

- **Redact before judging.** PII, PCI, PHI never reach the judge model. Use the redaction worker from mod-108 ex-02.
- **Store scores, not the judge prompt.** Judge prompts can contain user content; scores + evidence pointers are enough for debugging.
- **Evidence pointer, not evidence string.** Store a reference to the OTel trace; resolve the reply text from trace storage with access controls.

### 2.5 Implicit feedback signals

Users do not fill in Likert scales mid-call. They *behave*. Each behavior is an evidence signal; alone, each is noisy; aggregated per surface they are useful.

| Signal | How to compute | What it correlates with |
|---|---|---|
| **Re-ask rate** | User turn #N+1 is semantically similar to turn #N (embedding cosine ≥ τ) | Helpfulness failures |
| **Rapid barge-in** | Barge-in within 1.0 s of agent start | Wrong-answer signal, or long-prolog agent |
| **Call drop within 2 turns** | WebRTC/SIP disconnect close to turn boundary | Severe quality failure |
| **Session-end sentiment** | LLM sentiment on last two user turns | Dissatisfaction |
| **Explicit escalation** | User asked for human agent or ended with "this is useless" | Clear negative |
| **Repeat-session within N hours** | Same account returns on same topic | Resolution failure |
| **Silence after agent reply** | > N seconds of silence before user responds | Confusion signal |
| **Tool-call failure** | Tool returned error; agent did not recover | Hard failure |

Feedback schema:

```json
{
  "turn_id": "turn_...",
  "session_id": "sess_...",
  "signals": [
    {"name": "reask", "value": true, "confidence": 0.86, "details": {"cosine": 0.91}},
    {"name": "fast_barge_in", "value": true, "details": {"latency_ms": 480}},
    {"name": "silence_after_reply", "value": true, "details": {"duration_ms": 6400}}
  ],
  "timestamp_utc": "2026-12-14T19:02:33Z"
}
```

Compose into a **composite online quality score** per surface:

```
score = w_judge * norm(judge.mean)          // when sampled; else drop term
      + w_reask * (1 - reask_rate)
      + w_barge * (1 - fast_barge_rate)
      + w_drop  * (1 - call_drop_rate)
      + w_esc   * (1 - escalation_rate)
```

Weights come from a regression against **labelled historical incidents and surveys** — do not hand-set them. Re-fit weights quarterly; store the fit as an artifact.

### 2.6 Drift detection

Three distinct drift questions, three detector types. Pin the detector choice; do not silently swap.

| Drift | Features | Detector |
|---|---|---|
| **Input drift** | Incoming utterance length, language distribution, intent label mix, SNR estimate | Population Stability Index (PSI) on binned features |
| **Model-output drift** | Reply length, tool-call rate per intent, refusal rate, latency p50/p95 | Kolmogorov–Smirnov two-sample, windowed |
| **Quality drift** | Judge score per axis, implicit-feedback rates | Mann-Whitney U with bootstrap; alert on effect size |

Operational rules:

- **Windowing matters.** A 5-minute window catches deploys; a 24-hour window catches ramp-ups; keep both.
- **Alert ladder.** Warn at effect-size ≥ small; page at effect-size ≥ medium sustained for N windows.
- **Suppress during known deploys.** A deploy window is declared drift; there is no page from that. The window is logged and the detectors reset.
- **Per-surface, per-language, per-route breakdowns.** A macro drift detector hides a 40 % Spanish regression inside a 2 % overall move.

### 2.7 Incident back-feed

A production incident is a learning event. The back-feed turns it into an offline test the next release can be gated against.

SOP (per `backfeed/incident_to_gold.md`):

1. **Capture the event.** Trace id, implicit signals, judge score (if any), timestamp, route, language, user-consent state.
2. **Redact.** PII/PCI/PHI scrubbed via mod-108 ex-02; retention per `retention.yaml`.
3. **Replay.** Rebuild the turn from the trace into an eval item — same schema as exercise-04 items. Add ground-truth criteria.
4. **Promote to offline.**
   - If it's an ASR failure → to exercise-01 in-domain gold (after consent + redaction).
   - If it's a TTS mispronunciation → a new prompt in exercise-02's in-domain slice.
   - If it's a timing bug → an adversarial case in exercise-03.
   - If it's a content/policy failure → a new item in exercise-04 with rubric tag `adversarial_from_incident_<id>`.
5. **Sign the post-mortem.** C2PA manifest on the post-mortem PDF (ties mod-108 ex-05) with trace id + eval-item id references.
6. **Reverse search.** For each new item, scan the last 30 days of traces and tag turns with similar shape; retrospectively grade a sample. This catches the "we've been shipping this bug for weeks" case.
7. **Decision log.** Rubric or weight changes require a human sign-off recorded in `backfeed/decision_log.md`.

### 2.8 Report + dashboards

Online eval does not emit a single report; it emits time-series. The dashboards must show:

- Composite quality score per route (3-day trend + control-chart band).
- Judge scores per axis (same).
- Implicit signal rates per surface.
- Drift detector status with labeled deploy windows.
- Daily judge cost and budget consumption.
- Open-incident board (each incident with status and back-feed progress).

Keep every chart annotated with the pinned baseline from the latest offline eval (exercise-04). "Production is running 0.2 below offline-measured helpfulness" is actionable; "production is at 4.1" alone is not.

### 2.9 Decision rationale — three choices worth defending

1. **Judges are sampled, not universal.** Grading every turn is unaffordable and hits the user with judge-model privacy exposure. Sampling plus implicit feedback gives nearly all of the signal at a tiny fraction of the cost.
2. **Implicit feedback composed into a score with learned weights.** Hand-set weights drift; learned weights (against labelled incidents) stay honest. Re-fit quarterly; store as an artifact.
3. **Incident back-feed is a formal SOP, not an informal expectation.** Without a written and enforced workflow, incidents become folklore and the offline rulers go stale. A gated SOP that updates the offline sets is what actually closes the feedback loop.

### 2.10 Governance and safety ties

- **NIST AI RMF — Manage 4.1 (Monitor), 4.2 (Respond), Govern 5.1 (Document).** Online eval is the "monitor" cell; incident back-feed is the "respond + document" cell.
- **OWASP ML Top 10 — ML02 (Data Poisoning), ML06 (AI Supply Chain), ML09 (Output Integrity).** Drift detectors specifically defend against silent model swaps (supply chain) and distribution attacks on inputs (poisoning); output drift defends against regressions in generative behavior.
- **MITRE ATLAS — AML.TA0003 (Initial Access via Model Query), AML.T0051 (Prompt Injection), AML.T0043 (Craft Adversarial Data).** Oversampled routes include known-adversarial intents; the back-feed loop converts successful attacks into gold items and adversarial subsets.
- **Privacy / consent.** Every judged turn's user had to have consented in a way the product's policy allows. Retention per regulation (GDPR Art. 5 data-minimization; CCPA/CPRA deletion rights). Redaction before judge; storage behind access controls; audit log.
- **Fairness / disparate performance.** Per-language, per-locale, and per-demographic (where lawfully collected and consented) breakdowns surface fairness regressions online, where they matter.

## 3. Validation steps

1. **Sampling budget audit.** Weekly: daily-judge-cost vs budget; alert if > 85 % sustained. Hard-cap enforced.
2. **Judge consistency.** For 100 (turn, reply) pairs, grade online and re-grade offline with the identical config; scores should match within judge variance. Divergence means a redaction leak or a schema skew.
3. **Signal correlation study.** Quarterly: correlate each implicit signal with the (small) human-labeled post-mortem set. If correlation is weak, de-weight that signal.
4. **Drift detector health.** Inject a deliberate 10 % shift in a monitored feature during a safe window. Confirm the right detector fires and the right ladder level is reached.
5. **Back-feed round-trip.** For 10 historical incidents, confirm each produced (a) an eval item, (b) a tag in the right offline harness, (c) an entry in `decision_log.md`.
6. **Consent coverage.** Spot-check 200 judged turns. 100 % must carry consent evidence; 0 non-consented turns in the judge store.
7. **Dashboard literacy.** Ask an on-call engineer who did not build the dashboards to interpret a page. If they cannot, the dashboard is wrong.
8. **Deploy-window suppression.** Trigger a controlled deploy; confirm the detectors do not page and the deploy window is logged.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Sampling policy | 10 % | Base + stratum + oversample; hard cost cap; consent-aware | Anomaly-boost sampling; per-route calibration |
| Judge integration | 10 % | Same model/template/rubric SHA as offline; PII-redacted inputs | Cross-vendor spot-check judge |
| Implicit feedback | 15 % | ≥ 5 signals; schema versioned; composite score with learned weights | Weights re-fit quarterly; correlation study documented |
| Drift detection | 15 % | Input, output, and quality detectors; per-surface + per-language | Alert ladder with effect-size thresholds; deploy-window suppression |
| Incident capture | 10 % | Trace id, signals, consent artifact; retention policy | Automated capture templates |
| Back-feed SOP | 15 % | Written SOP; promotion rules for each offline harness; signed post-mortem | Reverse search over prior traffic; `decision_log.md` auto-updated |
| Privacy / consent | 10 % | Consent-aware sampling; redaction before judge; retention per policy | Per-jurisdiction retention; audit log |
| Dashboards + alerts | 5 % | On-call-literate; baselines annotated; alert runbooks | Composite score + axis sparklines; cost line |
| Governance ties | 5 % | NIST/OWASP/ATLAS hooks; fairness breakdowns | Disparate-impact thresholds (where lawful) |
| Reproducibility | 5 % | Weight fits stored as artifacts; detector configs pinned | Rerunnable historical replays |

Below 70 % is a rewrite. The two worst failures: (a) a judge pipeline running on live data with no redaction (privacy incident waiting to happen) and (b) incidents that never become offline items, leaving the offline gate blind to the next occurrence.

## 5. Common mistakes

- **Running the judge on raw user audio or raw user text.** Redact first. Always.
- **Grading everything.** The budget spiral is real; your users' experience of your release will suffer because you spent the compute on judging them.
- **Hand-set weights on the composite score.** They drift. Fit them.
- **One drift detector type for all signals.** PSI on continuous drift looks reasonable and is wrong; KS on categorical mix is also wrong. Match detector to feature type.
- **Alerting without an alert ladder.** Every page is "critical," so engineers start ignoring pages.
- **No deploy-window suppression.** Every deploy pages, and the on-call learns to tune out the page.
- **No incident back-feed.** You find the same bug three releases in a row.
- **Treating implicit feedback as truth.** Every signal is noisy; a single signal (e.g., re-ask rate) is not a conclusion.
- **Keeping judge prompts and responses forever.** You will have to deal with a data-subject deletion request. Set retention up front.
- **Macro-only dashboards.** The language or route that regressed does not live in the macro number.
- **Judge and policy out of sync.** When the agent's policy changes, the judge rubric needs the same bump — or you are scoring the new agent against the old rules.

## 6. References

Primary methodology and research anchors:

- "Mining Production Logs for Evaluation" / implicit-feedback literature — survey anchors in the recommender systems and conversational AI communities; search by title on `https://dl.acm.org/`
- "Monitoring and explainability of models in production" — `https://arxiv.org/abs/2007.06299`
- "A Survey on Concept Drift Adaptation" (Gama et al., ACM Computing Surveys) — `https://dl.acm.org/doi/10.1145/2523813`
- Population Stability Index (PSI) literature — multiple industry references; search by title
- Kolmogorov–Smirnov two-sample — statistics textbook

Open-source observability / eval tooling (practitioner examples; pin SHAs):

- OpenTelemetry Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- Prometheus — `https://prometheus.io/docs/`
- Grafana — `https://grafana.com/docs/`
- Great Expectations / Evidently AI (data drift) — resolve current project pages
- LangSmith / Langfuse / OpenAI Evals / Promptfoo — vendor-neutral tool list; resolve current pages

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- NIST AI RMF Generative AI Profile — `https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-risk-management-framework-generative-artificial`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- C2PA Specification — `https://c2pa.org/specifications/specifications/2.1/`

Privacy / consent references (consult the live, authoritative source):

- GDPR (EU) — `https://gdpr-info.eu/`
- CCPA / CPRA (California) — `https://oag.ca.gov/privacy/ccpa`

Related exercises in this module:

- exercise-01 — ASR eval (incidents back-feed into in-domain gold)
- exercise-02 — TTS eval (TTS incidents back-feed into prompt set)
- exercise-03 — Conversational eval (interrupt / latency incidents back-feed into adversarial corpus)
- exercise-04 — Content eval + CI merge gate (rubric and judge shared with online)
- exercise-06 — OpenTelemetry instrumentation (every online signal starts from a span)

Related modules:

- mod-108 — Safety / compliance / voice (consent artifact, PII redaction, C2PA on post-mortems)
- mod-109 — Latency architecture (OTel spans feed the drift detectors)
- mod-110 — Multimodal input (the event schema the pipeline consumes)

Source-policy note. Numeric thresholds in §2.3, §2.5, and §2.6 are starting points, not authoritative gates. Privacy regulations and governance frameworks evolve; always resolve the cited sources rather than trusting cached values.
