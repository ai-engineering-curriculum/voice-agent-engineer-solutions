# exercise-02 — Build the TTS Eval Harness — P.808 MOS, CMOS A/B, UTMOS + DNSMOS Proxies — Reference Solution

## 1. Solution overview

TTS evaluation is fundamentally different from ASR evaluation: there is no single reference string to diff against. "Did this synthesized clip sound good?" is a subjective question, and the only authoritative answer is **humans rating it**. The ITU-T standards exist because speech-quality labs have been doing this for decades and their methodology has been pressure-tested.

This exercise wires three rulers together:

1. **ITU-T P.808** — crowdsourced subjective MOS (Mean Opinion Score) via a standardized listening protocol. This is the gold standard when you need to publish a number that is directly comparable to published TTS results.
2. **CMOS (Comparative MOS) A/B** — pairs of clips (A vs B) rated on a −3 to +3 preference scale. CMOS is more sensitive than absolute MOS for comparing two engines or two versions of the same engine.
3. **UTMOS and DNSMOS** — neural-network proxies that *predict* MOS from the audio alone. They are cheap, run on every PR, and are the correct gate for CI. They are **not** a substitute for subjective testing; they are an early-warning tripwire.

The deliverable is a harness that runs all three, treats subjective testing as the source of truth and proxies as a fast gate, and gives you a documented path from "model change" to "signed-off sample set."

<!-- verify-at-runtime: ITU-T P.808 updates have been published since the original recommendation; use the current version from the ITU-T site (linked §6). UTMOS and DNSMOS public implementations are maintained open-source repos — pin a commit. -->

## 2. Implementation

### 2.1 Why all three rulers

| Ruler | What it measures | Cost | Cadence | Sensitivity |
|---|---|---|---|---|
| P.808 MOS | Absolute naturalness/intelligibility on 1–5 scale | ~$0.5–$2 per rating × thousands | Per release | Blunt — 0.1 MOS is small |
| CMOS A/B | Preference between two systems | Similar per-pair cost, fewer pairs needed | Per A/B | Fine — can resolve differences invisible to MOS |
| UTMOS / DNSMOS | A model's guess of MOS | ~0.01 s per clip on CPU | Per PR | Variable, but zero-cost to run |

You want all three because: proxies can shift without a human noticing (model drift in the metric); CMOS surfaces small quality deltas P.808 would miss; P.808 gives you the number you can publish next to a paper. **Any one alone is insufficient**.

### 2.2 Layout

```
tts-eval/
  versions.lock                 # UTMOS/DNSMOS SHAs, scoring tool versions
  prompts/
    en-us/                      # fixed text prompts for sampling
    es-419/
    ...
  samples/
    <engine>/<rev>/<lang>/<prompt_id>.wav    # produced by runners
  harness/
    render.py                   # synthesize samples from a system
    proxy.py                    # UTMOS + DNSMOS over samples/
    p808/                       # P.808 integration (see §2.4)
    cmos/                       # CMOS A/B harness (see §2.5)
  reports/
    <ts>-<engine>-<rev>.json
  ci/
    gate.py
  ethics/
    worker_pay.md               # fair-pay policy for crowdsourced listeners
    consent.md
```

### 2.3 Prompt set — fixed, versioned, representative

A proxy or human rater is only as good as the content you feed it. Build a fixed prompt set with three slices:

- **Phonetic coverage.** Harvard sentences (IEEE) or an equivalent phonetically balanced list in each language.
- **In-domain content.** 100–300 prompts drawn from your product's actual text (redacted). This is where product-specific regressions show up — your brand names, your numbers, your URLs.
- **Prosodic stress.** Questions, imperatives, long enumerations, dates/times, numbers, foreign words. These are where TTS engines fail first and ASR-guided development can miss.

Pin the prompt set under a SHA. Growth is fine; silent growth is not. Rerun a prior checkpoint on the new set to maintain the baseline line.

### 2.4 Subjective MOS via P.808

ITU-T P.808 specifies crowdsourced absolute-category-rating (ACR) listening tests: workers hear a stimulus and rate it on a 5-point scale (1 = Bad, 5 = Excellent). The recommendation defines:

- **Qualification tests** that a worker must pass before rating (hearing threshold, language competence).
- **Hidden reference / trapping stimuli** interleaved to detect bad listeners.
- **Per-stimulus number of ratings** (typically ≥ 15 for a useful mean).
- **Session length** limits to prevent fatigue.
- **Reporting** — mean + 95 % CI, per-stimulus and per-condition.

Two sensible operational paths:

1. **Microsoft's P.808 Toolkit** — open-source templates and analysis scripts implementing the recommendation on Amazon Mechanical Turk. Clone, pin a SHA, re-use their trapping stimuli and qualification flow. This is the most-used public implementation.
2. **A commercial vendor** that advertises P.808 compliance. You give them `(audio_url, condition_id, language)` tuples and get back ratings. Check their documentation for how they implement qualification and attention checks and keep a record of their methodology.

Either way, the harness owns:

- The **sample manifest** (`sample_id`, `engine`, `rev`, `prompt_id`, `audio_sha256`, `language`, `condition`).
- The **conditions** under test — usually "current production", "candidate", and at least one pinned anchor (e.g., a known-good checkpoint you never change, so you can detect listener-panel drift).
- A **fair-pay policy** — pay at or above local prevailing minimum, document it, and publish `ethics/worker_pay.md`. Underpaying listeners produces noisy data and is ethically indefensible.
- **Post-processing** to the P.808 spec — remove listeners who fail traps, recompute MOS with 95 % CI (bootstrap or t-based), report at condition level.

Report shape:

```json
{
  "p808": {
    "conditions": {
      "prod":       {"n_ratings": 920, "mos": 4.18, "ci95": 0.04, "n_listeners": 92},
      "candidate":  {"n_ratings": 924, "mos": 4.26, "ci95": 0.04, "n_listeners": 94},
      "anchor":     {"n_ratings": 918, "mos": 4.09, "ci95": 0.04, "n_listeners": 93}
    },
    "listener_filtering": {"dropped_for_traps": 7, "qualified": 101},
    "test_date_utc": "2026-12-14T12:00:00Z",
    "toolkit": {"name": "microsoft/P.808", "sha": "<pinned>"}
  }
}
```

### 2.5 CMOS A/B

CMOS gives workers pairs `(A, B)` and asks them to rate preference from −3 (A much worse) to +3 (A much better). It is more sensitive than absolute MOS because it uses each listener as their own control.

Harness structure:

- **Pair generator** — all `(prod, candidate)` pairs on a fixed prompt subset, each presented in both orders and to multiple listeners. Randomize order per listener; record which order they heard.
- **Scoring** — fit a per-pair mean preference, flip signs on reversed-order presentations, then per-condition mean preference with a paired bootstrap CI.
- **Threshold interpretation** — CMOS ± 0.1 is often "within noise" in large runs; ± 0.3 is noticeable; ± 0.5 is a clear preference. Publish the CI, not just the mean.

Report:

```json
{
  "cmos": {
    "prod_vs_candidate": {"mean": +0.24, "ci95": 0.06, "n_pairs": 300, "n_listeners": 60},
    "notes": "+ means candidate preferred over prod"
  }
}
```

### 2.6 UTMOS and DNSMOS — proxies

Both are neural predictors of subjective quality. They differ in intent:

- **UTMOS** (SaruLab, Interspeech 2022 VoiceMOS Challenge winner) — predicts naturalness MOS for TTS/VC. Public reference implementation and pretrained weights at `github.com/sarulab-speech/UTMOS22`.
- **DNSMOS P.835 / DNSMOS Pro** (Microsoft, DNS Challenge) — predicts P.835 subjective dimensions (signal quality, background noise, overall) from the audio alone. Weights and inference code in the Microsoft DNS-Challenge repo.

```python
# harness/proxy.py
from utmos import Score as UtmosScore          # pinned from sarulab-speech/UTMOS22
from dnsmos import DNSMOSP835                  # pinned from microsoft/DNS-Challenge

utmos = UtmosScore(ckpt_sha="<pinned>")
dnsmos = DNSMOSP835(ckpt_sha="<pinned>")

def score_sample(wav_path, sr):
    return {
        "utmos":           utmos.score(wav_path, sr),
        "dnsmos_sig":      dnsmos.sig(wav_path, sr),
        "dnsmos_bak":      dnsmos.bak(wav_path, sr),
        "dnsmos_ovrl":     dnsmos.ovrl(wav_path, sr),
    }
```

**How to use them responsibly:**

- **They are a tripwire, not a verdict.** A candidate that beats prod on UTMOS by +0.15 might lose a CMOS A/B. Proxies are permitted in CI; they are not permitted as the only signal before a release.
- **Pin the proxy model.** A newer UTMOS release can shift absolute values. Pin a checkpoint SHA and version-bump via PR with a before/after comparison on a fixed set.
- **Anchor samples.** Include the same anchor samples in every run; a drift of absolute proxy score on the anchor is a proxy-model drift, not a system change.
- **Stratify.** Compute proxy MOS by prompt bucket (phonetic, in-domain, prosodic). Hiding stress-slice regressions behind a pooled mean is the single most common proxy failure.

### 2.7 Report schema (full)

```json
{
  "harness_sha":    "<git>",
  "engine":         {"name": "my-tts", "revision": "<pinned>", "config": {...}},
  "prompt_set":     {"sha": "<pinned>", "size": 300},
  "proxies": {
    "utmos":        {"mean": 4.17, "per_stratum": {...}, "ckpt_sha": "<pinned>"},
    "dnsmos":       {"sig": 3.98, "bak": 4.05, "ovrl": 3.92, "ckpt_sha": "<pinned>"}
  },
  "p808":   {...},                   // see §2.4
  "cmos":   {...},                   // see §2.5
  "cost_usd":       48.12,
  "wall_clock_s":   3920,
  "timestamp_utc":  "2026-12-14T19:02:33Z"
}
```

### 2.8 CI merge gate (proxies only)

CI runs proxies on every PR; subjective tests are off-cycle (weekly or per release). Suggested thresholds (starting values):

| Metric | Fail-gate threshold |
|---|---|
| UTMOS mean | < −0.08 vs baseline |
| UTMOS, worst stratum (e.g., numbers, in-domain) | < −0.15 |
| DNSMOS OVRL | < −0.1 |
| DNSMOS BAK (background cleanliness) | < −0.1 |
| Variance of UTMOS per prompt | > +30 % (consistency regression) |

Any gate failure requires a CMOS A/B before merge. Gains large enough to look suspicious (> +0.2 UTMOS with no code change) also block, pending investigation.

### 2.9 Decision rationale — three choices worth defending

1. **Three rulers, not one.** Proxies are cheap and drift-prone; subjective MOS is slow and noisy; CMOS is sensitive but doesn't give an absolute number. Each is wrong alone and together they cover each other.
2. **Fixed prompt set under a SHA.** Any change to prompts changes the metric. Grow by PR, re-run prior checkpoint on the new set to keep the baseline line.
3. **Fair pay as part of the methodology.** Underpaid listeners produce noisy, biased data (incentive to rush, incentive to game attention checks). It is cheaper and more scientifically defensible to pay fairly and get clean data than to filter aggressively after the fact.

### 2.10 Governance, safety, and ethics ties

- **NIST AI RMF — Measure 2.7 (Monitoring), 2.8 (Usability), 3.2 (Security).** Subjective testing is the usability measure for a voice system; proxy drift falls under monitoring.
- **OWASP ML Top 10 — ML02 (Data Poisoning), ML07 (Transfer-learning attack).** A fine-tuned proxy model can silently drift or be influenced by the training data its vendor used. Keep proxies pinned; the anchor samples are the drift detector.
- **MITRE ATLAS — AML.T0049 (Verify attack via output).** Record samples that score abnormally high or low so you can audit for adversarial synthesis or model-memorization bugs.
- **Ethics / listener welfare.** Fair pay per published policy; rotating listeners to prevent fatigue; mental-health considerations if content includes sensitive text — exclude it. Written consent; right to withdraw; data retention aligned with mod-108 ex-02 (PII) and ex-04 (consent).
- **Voice-cloning / synthetic-media provenance.** When samples are published externally (e.g., in a report), attach a C2PA manifest (ties to mod-108 ex-05). This is particularly important if the TTS is a voice clone.

## 3. Validation steps

1. **Fixture round-trip.** For 10 committed sample WAVs, assert UTMOS and DNSMOS outputs match committed fixtures. A silent proxy-model upgrade is a silent metric shift.
2. **Anchor drift.** Include 50 anchor clips (never changed) in every run. Assert their proxy means are within ±0.03 of their last 10 runs. Larger drift triggers a halt.
3. **Panel drift (P.808).** The anchor condition in the P.808 run tracks MOS from the pinned anchor samples. If anchor MOS drifts > 0.1 across tests, the listener panel has drifted and the comparison is contaminated.
4. **Trap-failure audit.** For every P.808 run, review the distribution of trap failures. A trap-failure rate > 20 % means the test design (or the labor pool) is broken.
5. **CMOS dry run.** Run `prod vs. prod` (same system against itself, different seeds). Mean preference should be within ±0.05 of zero with a CI that spans zero. If not, the test harness is biased.
6. **Pair-order control.** For every CMOS pair, confirm both orders ran and the sign was flipped correctly before averaging.
7. **Stratum consistency.** Each proxy report includes per-stratum breakdowns. Assert the per-stratum means sum/average back to the pooled mean within floating-point.
8. **Report reproducibility.** Re-run proxies on the same `samples/` directory and the same checkpoints; numbers must be bit-identical.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Prompt set hygiene | 10 % | Fixed under a SHA; phonetic + in-domain + prosodic slices; language-specific | Grown via PR; prior checkpoint re-run on growth |
| Proxy wiring (UTMOS + DNSMOS) | 10 % | Pinned checkpoints; stratified reporting; anchor samples | Second proxy for consistency (e.g., MOSNet, NISQA) |
| P.808 integration | 15 % | Uses an ITU-T-aligned toolkit; qualification + traps + ≥15 raters/stimulus; MOS + 95 % CI; fair pay documented | Listener-panel drift test; per-condition demographics |
| CMOS A/B | 15 % | Pair generator both orders; paired bootstrap CI; anchor condition | Blinded pairs; per-stratum CMOS |
| Subjective-vs-proxy integration | 10 % | Proxies used only as CI gate; subjective runs required before release | Documented divergence cases; proxy recalibration on new subjective data |
| Report schema | 5 % | Includes engine config, proxy SHAs, prompt-set SHA, costs | Dashboard + trend; PR comment |
| CI merge gate | 10 % | Thresholds per proxy and worst-stratum; gains flagged | Per-engine calibration; weekly subjective diff |
| Ethics / listener welfare | 10 % | Fair-pay policy; consent; sensitive-content exclusions | Published policy; rotation to prevent fatigue |
| Governance ties | 10 % | NIST/OWASP/ATLAS hooks; C2PA on published samples when relevant | License-aware publication; cloning-provenance checks |
| Reproducibility | 5 % | Fixtures committed; proxies deterministic on same input | Signed report artifact |

Below 70 % is a rewrite. The two most frequent failures: (a) using UTMOS or DNSMOS as the only signal and shipping a regression a subjective test would have caught, and (b) running a P.808 test without qualification/traps and claiming "MOS 4.3" from noise.

## 5. Common mistakes

- **Treating UTMOS/DNSMOS as the verdict.** They are predictors. Real listeners are the verdict. Ship behind a subjective test.
- **Not pinning the proxy checkpoint.** A weekend `pip install --upgrade` changes your metric.
- **Ignoring anchor samples.** Without an anchor, you cannot distinguish "the metric moved" from "the system moved."
- **Running P.808 without qualification/traps.** You will measure "uninterested workers on MTurk" rather than listener preference.
- **Underpaying listeners.** Cheap and noisy; expensive to clean up. Pay fairly, document it.
- **Comparing MOS across different panels.** A listener panel is a ruler; different panels produce different numbers. Keep a stable panel or an anchor condition.
- **Single-prompt-set evaluation.** Fine on phonetic coverage, blind to product-specific failures (numbers, names). Stratify.
- **Hiding CMOS CI.** A CMOS mean without a CI is unactionable. "+0.1 ± 0.3" is not a win.
- **Over-sampling the easy prompts.** 500 greetings and 10 number strings are a biased ruler; your product's first number-heavy release will embarrass you.
- **Silent sample ordering.** Not randomizing within a session leaks order effects into both P.808 and CMOS. Randomize; record what was played in what order.
- **Publishing clones without provenance.** External samples from cloned voices without C2PA invite misuse claims. Attach provenance; see mod-108 ex-05.

## 6. References

Standards:

- ITU-T Recommendation P.808 — "Subjective evaluation of speech quality with a crowdsourcing approach" — `https://www.itu.int/rec/T-REC-P.808`
- ITU-T Recommendation P.800 — "Methods for subjective determination of transmission quality" — `https://www.itu.int/rec/T-REC-P.800`
- ITU-T Recommendation P.800.1 — "Mean opinion score (MOS) terminology" — `https://www.itu.int/rec/T-REC-P.800.1`
- ITU-T Recommendation P.835 — subjective dimensions (signal/background/overall) — `https://www.itu.int/rec/T-REC-P.835`

Public toolkits and models:

- Microsoft P.808 Toolkit (open-source implementation) — `https://github.com/microsoft/P.808`
- UTMOS (SaruLab) — `https://github.com/sarulab-speech/UTMOS22`
- UTMOS paper — `https://arxiv.org/abs/2204.02152`
- DNSMOS / DNS-Challenge (Microsoft) — `https://github.com/microsoft/DNS-Challenge`
- DNSMOS paper — `https://arxiv.org/abs/2010.15258`
- DNSMOS P.835 paper — `https://arxiv.org/abs/2110.01763`

Supporting evaluation infrastructure:

- Hugging Face `evaluate` — `https://huggingface.co/docs/evaluate/`
- Harvard sentences (IEEE 1969 list) — many public mirrors; cite the IEEE original rather than a mirror

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- C2PA Specification — `https://c2pa.org/specifications/specifications/2.1/`

Related exercises in this module:

- exercise-01 — ASR eval harness (the other speech-side ruler)
- exercise-03 — Conversational eval (TTS cleanness interacts with turn-latency and barge-in detection)
- exercise-04 — Content eval + CI merge gate (where this harness plugs in)
- exercise-05 — Online eval (sampled judges, implicit feedback complementing offline MOS)
- exercise-06 — OpenTelemetry instrumentation (TTS span attributes carry proxy-MOS back-fill)

Source-policy note. Numeric thresholds in §2.8 are starting points, not authoritative gates. The ITU-T recommendations and the open-source toolkit implementations change; always resolve the links above and pin a SHA rather than trusting cached values.
