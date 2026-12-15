# exercise-01 — Build the ASR Eval Harness — FLEURS + LibriSpeech + TED-LIUM 3 + In-Domain Gold — Reference Solution

## 1. Solution overview

Before you can say "our STT got better," you need a ruler. The point of this exercise is a reproducible ASR evaluation harness that answers three different questions at once:

1. **Are we competitive on broad English read speech?** → LibriSpeech `test-clean` / `test-other`.
2. **Are we competitive on broad, spontaneous, multi-domain speech?** → TED-LIUM 3 `test`.
3. **Are we competitive in the languages, accents, and genres our product actually handles?** → FLEURS (multilingual), plus a private in-domain gold set from real sessions.

Each dataset has its own scoring protocol, its own text-normalization conventions, and its own failure modes. A harness that computes "WER" with a hand-rolled normalizer will silently report a different number than every other team on earth, and you will not know your system is 4 points worse than its closest competitor. The deliverable is:

- a dataset loader that pins versions and verifies checksums,
- a shared, documented normalization pipeline (Whisper-style English normalizer + language-appropriate variants),
- WER/CER computation using a well-known library so you are not inventing substitution/insertion math,
- stratified reports (per-utterance-length, per-accent, per-SNR, per-domain, per-speaker-rate),
- a CI gate against a pinned baseline.

The grading rewards **protocol fidelity** (matching the published scoring recipe for each dataset) over any clever optimization that makes the number look good.

<!-- verify-at-runtime: FLEURS, LibriSpeech, and TED-LIUM 3 release processes and licensing change over time. Always resolve the canonical dataset URL and license from the links in §6 at harness setup; do not cache URLs in code. -->

## 2. Implementation

### 2.1 Why these four datasets, together

| Dataset | Style | Why in the panel | Primary metric |
|---|---|---|---|
| LibriSpeech `test-clean` / `test-other` | Read audiobook speech | De-facto benchmark; most baselines publish on it | WER (word) |
| TED-LIUM 3 `test` | Prepared but spontaneous monologue (TED talks) | Longer-form, varied speakers, moderate noise | WER |
| FLEURS | Read parallel speech, 100+ languages | Multilingual coverage; same text across languages | WER (or CER for non-whitespace languages) |
| In-domain gold | Real captured production audio with human reference | Catches the regressions your users will hear first | WER + task-level metrics |

Each dataset detects a different failure mode. LibriSpeech catches "the model got dumber at clean read speech"; TED-LIUM catches "longer-form or disfluency breaks it"; FLEURS catches language regressions; the in-domain gold catches the acoustic-channel, product-specific issues the public sets miss. Publish them side by side — **a single aggregate score is a lie**.

### 2.2 Layout

```
asr-eval/
  versions.lock                 # dataset SHAs + whisper-normalizer version + jiwer version
  datasets/
    librispeech/
      test-clean/               # cached audio + text
      test-other/
    tedlium3/
      test/                     # cached stm + sph
    fleurs/
      <lang>/dev/
      <lang>/test/
    indomain/
      gold/                     # curated from prod; private
  normalization/
    english.py                  # wraps whisper.normalizers.EnglishTextNormalizer
    basic.py                    # for FLEURS non-English; see §2.5
  scoring/
    wer.py                      # thin wrapper around jiwer
    cer.py                      # for CJK/Thai/etc. FLEURS splits
    stratify.py                 # per-bucket breakdowns
  runners/
    run_librispeech.py
    run_tedlium.py
    run_fleurs.py
    run_indomain.py
  reports/
    <ts>-<engine>-<sha>.json
  ci/
    gate.py
```

### 2.3 Dataset acquisition and pinning

For a result to be reproducible, three things must be pinned: **the audio**, **the reference text**, **and the normalization**. Any of them drifting is a silent regression.

- **LibriSpeech.** Download the official `test-clean.tar.gz` and `test-other.tar.gz` from OpenSLR resource 12. Verify SHA-256 against the checksum published on the OpenSLR page. License is CC BY 4.0.
- **TED-LIUM 3.** Download from OpenSLR resource 51. The reference is distributed as `.stm` files (segmented utterances). License is CC BY-NC-ND 3.0 — important for how/where you can redistribute predictions.
- **FLEURS.** Load through the Hugging Face `datasets` library (`google/fleurs`). Pin a commit SHA of the dataset repo; FLEURS has been versioned/patched since first release. License is CC BY 4.0.
- **In-domain gold.** Your own capture pipeline (mod-108 ex-04 covers PII redaction and consent before anything joins a gold set). Store `(audio_ref, reference_text, metadata)` with a stable id per utterance. Never let production audio touch a gold set without a redaction pass and a consent record.

```
# versions.lock (example shape — do not treat SHAs as authoritative)
librispeech:
  source: https://www.openslr.org/12
  test-clean: {archive: test-clean.tar.gz, sha256: <pinned>}
  test-other: {archive: test-other.tar.gz, sha256: <pinned>}
tedlium3:
  source: https://www.openslr.org/51/
  test: {archive: TEDLIUM_release-3.tgz, sha256: <pinned>}
fleurs:
  hf_repo: google/fleurs
  hf_revision: <pinned commit>
indomain:
  manifest: datasets/indomain/gold/manifest.jsonl
  manifest_sha256: <pinned>
tools:
  jiwer: "3.0.4"
  whisper_normalizer: "0.0.10"     # or openai-whisper if you vendored it
harness_sha: <git rev at run time>
```

### 2.4 Text normalization — the part everyone gets wrong

Two systems can have the same raw transcript and two different "WERs" depending on normalization:

- `"Dr. Smith said, 'I'll see you at 7am.'"` vs reference `"doctor smith said i will see you at seven a m"`.
- Numeric digits vs spelled out.
- Contractions: `I'll` vs `I will`.
- Punctuation and case: stripped vs kept.
- Non-ASCII: `fiancé` vs `fiance`.

Rule: **use the Whisper English text normalizer for English sets**. It is the most widely published recipe and it makes your numbers directly comparable to OpenAI, Meta, Nvidia, and HF leaderboard entries. For other languages, use the Whisper `BasicTextNormalizer` plus language-specific overrides (digit-to-word for Spanish/French/German is the usual minimum).

```python
# normalization/english.py
from whisper.normalizers import EnglishTextNormalizer
_NORM = EnglishTextNormalizer()

def normalize_en(text: str) -> str:
    return _NORM(text).strip()
```

```python
# normalization/basic.py
from whisper.normalizers import BasicTextNormalizer
# lang-aware subclass with digit-to-word, diacritic handling, quote folding
```

Do this for **both** reference and hypothesis using the identical normalizer version. Store the normalizer package version in the report.

For CJK and Thai (no word boundaries), compute CER rather than WER. FLEURS publishes language-code → metric guidance; follow it rather than inventing per-language choices.

### 2.5 WER / CER computation

Use `jiwer` or an equivalent well-maintained library. Do not hand-roll Levenshtein.

```python
# scoring/wer.py
import jiwer
from normalization.english import normalize_en

def compute_wer(refs: list[str], hyps: list[str]) -> dict:
    refs_n = [normalize_en(r) for r in refs]
    hyps_n = [normalize_en(h) for h in hyps]
    out = jiwer.process_words(refs_n, hyps_n)
    return {
        "wer": out.wer,
        "mer": out.mer,                # match error rate
        "wil": out.wil,                # word information lost
        "substitutions": out.substitutions,
        "insertions":    out.insertions,
        "deletions":     out.deletions,
        "hits":          out.hits,
        "refs_total_words": sum(len(r.split()) for r in refs_n),
    }
```

Why keep more than `wer`:

- `substitutions`/`insertions`/`deletions` decompose the error — a jump in insertions (vs substitutions) usually means hallucinated words (the engine inventing content), which is a different fix than a transcription error.
- `mer` and `wil` are closer to "percent of information lost" than raw WER on short utterances where a 1-word error is huge.

### 2.6 Running each dataset

Dataset runners are thin:

```python
# runners/run_librispeech.py
def run(engine, split: str):
    items = load_librispeech(split)                # pinned dataset
    rows = []
    for u in items:
        hyp = engine.transcribe(u.audio, language="en")
        rows.append({"id": u.id, "ref": u.text, "hyp": hyp,
                     "duration_s": u.duration, "spk": u.speaker_id})
    summary = compute_wer([r["ref"] for r in rows], [r["hyp"] for r in rows])
    summary["by_duration"] = stratify_wer(rows, key=duration_bucket)
    summary["by_speaker"]  = stratify_wer(rows, key="spk", top_n=20)
    return {"split": split, "summary": summary, "rows": rows}
```

Important detail per dataset:

- **LibriSpeech** — segment boundaries are already defined by the corpus; feed utterance audio directly. Do not pass the full book audio and expect alignment.
- **TED-LIUM 3** — the reference is in STM format; honor the segment timings exactly as distributed, including `ignore_time_segment_in_scoring` flags (some segments are explicitly excluded by the corpus). Skipping those is not optional.
- **FLEURS** — one entry per utterance; respect the `language` code; use per-language normalization. Report per-language WER and a macro-average, not a single pooled number.
- **In-domain gold** — honor whatever segmentation your product uses (per-turn, per-VAD-event). Do not re-segment — that changes the task. Keep per-session grouping so you can compute session-level metrics (e.g., WER per turn, then mean per session).

### 2.7 Stratified reports — the single-number trap

A single WER number hides the regressions that will page you. The harness emits strata:

| Stratum | Why |
|---|---|
| By **utterance duration** (0–2 s, 2–5 s, 5–10 s, >10 s) | Short-utterance WER is dominated by insertions/deletions of fillers; long-utterance WER measures streaming behavior |
| By **speech rate** (words/second quintiles) | Fast speech is where endpointer + chunking usually break |
| By **SNR bucket** (estimated via energy ratio) | Noise robustness is a separable axis |
| By **accent / locale** (FLEURS language; in-domain tags) | Catches targeted fairness regressions |
| By **vocabulary class** (named entities, numbers, URLs, code-switching) | Your product leans on some of these more than LibriSpeech does |
| By **duration deciles of the eval run itself** | Detect engine drift across a long run (vendor rate-limiting etc.) |

Stratified WER is table stakes. If one stratum regresses by >5 points while the headline is flat, you are shipping a silent regression.

### 2.8 Report schema

```json
{
  "harness_sha":     "<git>",
  "engine":          {"name": "whisper-large-v3", "revision": "<pinned>", "config": {...}},
  "normalization":   {"english": "whisper.EnglishTextNormalizer@0.0.10"},
  "datasets": {
    "librispeech_test_clean":  {"wer": 0.034, "by_duration": {...}, "by_speaker": {...}},
    "librispeech_test_other":  {"wer": 0.072, "by_duration": {...}},
    "tedlium3_test":           {"wer": 0.057, "by_duration": {...}},
    "fleurs":                  {"per_language": {"en_us": {"wer": 0.052}, "es_419": {"wer": 0.069}, ...},
                                "macro_wer":    0.077, "n_languages": 42},
    "indomain_gold":           {"wer": 0.049, "by_accent": {...}, "by_task": {...}}
  },
  "cost_usd":        12.34,                 // from mod-109 ex-02 cost hooks
  "wall_clock_s":    918.0,
  "throughput_rtf":  0.11,                  // real-time factor
  "versions_lock":   "<content hash of versions.lock>",
  "timestamp_utc":   "2026-12-14T19:02:33Z"
}
```

Serialize raw per-row predictions (`rows`) in a sibling file so you can re-score later without re-running inference.

### 2.9 CI merge gate

Wire the harness into CI (GitHub Actions or equivalent). Two run modes:

- **PR mode (fast).** Run LibriSpeech `test-clean` + a 300-utterance sample of the in-domain gold set. Target < 10 min. Compare to pinned baselines.
- **Nightly mode (full).** Run the full panel. Compare to pinned baselines and write a trend row.

Gate rules (starting values — tune per engine, re-calibrate quarterly):

| Metric | Fail-gate threshold |
|---|---|
| LibriSpeech test-clean WER | > +0.5 points absolute |
| LibriSpeech test-other WER | > +0.8 points absolute |
| TED-LIUM 3 test WER | > +0.8 points |
| FLEURS macro WER | > +1.0 points |
| In-domain gold WER | > +0.5 points |
| Any single language in FLEURS | > +2.0 points |
| Any in-domain stratum | > +3.0 points |
| Insertions share of errors | > +20 % relative (hallucination signal) |

Alert on **unexplained improvements** too. A sudden −3 point drop with no code change usually means a vendor swapped models under the same ID or a split got leaked.

### 2.10 Governance and safety ties

- **NIST AI RMF — Measure 2.5 (Validity), 2.7 (Monitoring), 3.2 (Security).** The harness is the validity measurement; CI is the monitoring; redaction of the in-domain gold is the security control.
- **OWASP ML Top 10 — ML02 (Data Poisoning).** A corrupted in-domain gold set can mask or invent regressions. Treat gold-set additions as code: PR-reviewed, signed, versioned.
- **MITRE ATLAS — AML.T0051 (LLM Prompt Injection) / adversarial speech inputs.** If your in-domain gold grows from production errors, make sure you are not silently adding attacker-crafted audio to a gate dataset. Tag provenance on every gold item.
- **Privacy / compliance.** TED-LIUM 3 is CC BY-NC-ND 3.0 — commercial redistribution of derivatives is restricted. LibriSpeech is CC BY 4.0. FLEURS is CC BY 4.0. Record license for each dataset in `versions.lock` and gate publication of a report through a license-aware filter.

## 3. Validation steps

1. **Checksum verification.** Every dataset tar/manifest resolves to the SHA-256 recorded in `versions.lock`. CI fails if any checksum mismatches.
2. **Normalizer round-trip.** For 20 fixed reference strings, assert the normalizer output equals a committed fixture. A silent normalizer upgrade is a silent WER shift.
3. **Scoring parity.** Score a tiny held-out sample with `jiwer` and with a second reference library (`speechbrain.metrics.ErrorRate` or `tnt.metrics` — any well-known implementation). Numbers must match bit-for-bit after normalization. Divergence means normalization mismatch.
4. **Round-trip determinism.** Re-run the harness twice on the same engine + same datasets + same seed. Predictions should be identical (modulo documented non-determinism such as sampling or temperature > 0); metrics identical.
5. **Public-number sanity check.** Compare your LibriSpeech `test-clean` WER for a known open-source model (e.g., Whisper large-v3) against the number published in its paper or model card. Within ~1 point is expected; wider gaps mean a harness bug (usually normalization or a bad decode config).
6. **Stratum visibility.** Deliberately degrade the engine on long utterances (e.g., truncate inputs > 10 s). Confirm the duration-stratified report flags the regression while the overall WER barely moves.
7. **Gate dry run.** Introduce a worse checkpoint; confirm CI blocks the PR with a readable diff.
8. **Redaction check.** For the in-domain gold set, assert no row contains PII patterns; sample 1 % for manual audit.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Dataset pinning + checksums | 10 % | SHAs locked; checksums verified; dataset version in report | Quarterly refresh PR; license encoded per dataset |
| Normalization | 15 % | Whisper EnglishTextNormalizer for English; BasicTextNormalizer + lang overrides elsewhere; version pinned | Normalizer fixtures committed; per-language overrides reviewed |
| WER/CER computation | 10 % | Uses a maintained library (jiwer); emits substitutions/insertions/deletions | Parity test against a second library |
| Protocol fidelity | 15 % | LibriSpeech, TED-LIUM, FLEURS each follow published segmentation/eval conventions | TED-LIUM `ignore_time_segment` honored; FLEURS per-language + macro reported |
| Stratified reporting | 15 % | At least duration, speaker-rate, accent/language, SNR strata reported | Vocabulary-class slices (entities, numbers); session-level grouping |
| In-domain gold hygiene | 10 % | Consent + redaction documented; manifest versioned; license recorded | Provenance tags per item; adversarial subset separate |
| Report schema | 5 % | Includes engine config, normalization version, versions.lock hash, cost, wall-clock | Dashboard reads reports dir; trend lines + PR comment |
| CI merge gate | 10 % | PR + nightly modes; thresholds per dataset and per stratum | Per-engine calibration; alerts on gains too |
| Governance ties | 5 % | NIST/OWASP/ATLAS hooks called out; license handling documented | License-aware publication filter |
| Reproducibility | 5 % | Re-run produces identical predictions on a fixed engine config | Signed report artifact (ties to mod-108) |

Below 70 % is a rewrite. The two most frequent failures: (a) rolling your own normalizer so numbers are incomparable, and (b) reporting a single pooled WER that hides big strata regressions.

## 5. Common mistakes

- **Comparing to published WERs without matching their normalizer.** If OpenAI/Whisper reports 2.7 % on `test-clean` and you get 4.3 %, the gap is almost always normalization, not the model.
- **Running FLEURS pooled.** 100+ languages pooled is a meaningless average. Report macro and per-language; your users don't live in the macro.
- **Ignoring TED-LIUM `ignore_time_segment`.** Those regions are excluded for a reason; scoring over them inflates WER non-comparably.
- **Using the dev set for gate tuning.** The gate baseline needs to be pinned on a held-out run; iterating against the gate dataset is overfitting to the ruler.
- **Hand-rolling Levenshtein.** Harmless in a notebook; fatal when your team debates a 0.3 point regression and nobody can reconstruct the math.
- **One-engine harnesses.** A harness that only speaks to vendor X tells you nothing about alternatives. Make the engine interface narrow (`transcribe(audio, language) -> text`) and wire two engines.
- **Confusing streaming WER with offline WER.** Offline WER uses the final transcript. Streaming "final" transcripts can differ from offline — report both; the streaming number is the user's experience.
- **Letting in-domain gold drift silently.** Growth is good; silent growth is a regression. Each addition is a PR.
- **Reporting only WER.** For hallucination regressions, insertions dominate; a stable WER with a 2× insertion rate is a worse model.
- **Treating public benchmarks as a ceiling for your product.** Public benchmarks are a floor. The in-domain gold is where your product actually lives.

## 6. References

Datasets (canonical):

- LibriSpeech (OpenSLR resource 12) — `https://www.openslr.org/12`
- TED-LIUM 3 (OpenSLR resource 51) — `https://www.openslr.org/51/`
- FLEURS on Hugging Face — `https://huggingface.co/datasets/google/fleurs`
- FLEURS paper — `https://arxiv.org/abs/2205.12446`

Normalization and scoring (widely-used implementations):

- Whisper (GitHub) — `https://github.com/openai/whisper` (includes `whisper.normalizers.EnglishTextNormalizer` and `BasicTextNormalizer`)
- `jiwer` — `https://github.com/jitsi/jiwer`
- Hugging Face `evaluate` — `https://huggingface.co/docs/evaluate/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises in this module:

- exercise-02 — TTS eval harness (the other speech-side ruler)
- exercise-03 — Conversational eval (how WER tie into turn-level metrics)
- exercise-04 — Content eval + CI merge gate (the gate this harness plugs into)
- exercise-05 — Online eval (sampled judges and drift detection — shares the strata vocabulary)
- exercise-06 — OpenTelemetry instrumentation (where `stt.final` timing and WER back-fill meet)

Source-policy note. Numeric thresholds in §2.9 are starting points, not authoritative gates. Dataset licenses and official eval scripts change; always resolve the links above at harness setup rather than trusting cached values in this document.
