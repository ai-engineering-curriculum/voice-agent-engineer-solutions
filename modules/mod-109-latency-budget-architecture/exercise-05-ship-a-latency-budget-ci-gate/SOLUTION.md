# exercise-05 — Ship a Latency Budget CI Gate — Reference Solution

## 1. Solution overview

The budget from exercise-01, the OTEL spans from exercise-02, the streaming graph from exercise-03, and the regional design from exercise-04 all decay the same way: someone merges a PR that silently adds 200 ms to a leg and nobody notices until the first user complaint. A CI gate makes that regression fail the build before merge.

A good latency gate has three properties:

1. **Deterministic.** The same code must produce the same verdict. That rules out any gate that depends on real vendor TTFT variability. Vendors are stubbed; the gate measures *the pipeline overhead around the vendors*, not the vendors themselves.
2. **Budget-aligned.** The thresholds come from the exercise-01 budget doc, not from arbitrary numbers. When the budget changes, the gate changes with it.
3. **Honest about what it misses.** A unit-level gate can't catch real vendor regressions or cold-start pathology. Those need a separate, less-frequent canary-driven gate. The doc names the gap.

This solution ships three things:

- A **Python test harness** (`pytest`) that spins up the streaming pipeline from exercise-03 against stub vendors, drives one turn, and reads OTEL spans to assert per-leg timings.
- A **GitHub Actions workflow** that runs the harness on every PR and publishes the span data as an artifact.
- A **budget-in-code** file (`budget.yaml`) that encodes the exercise-01 numbers so the budget doc and the CI check never drift apart.

<!-- verify-at-runtime: Specific pytest / GitHub Actions / OpenTelemetry versions update frequently. Pin everything in a lockfile and re-check the semconv page before generalizing. -->

## 2. Implementation

### 2.1 Budget-in-code — `budget.yaml`

```yaml
# modules/mod-109-latency-budget-architecture/budget.yaml
# Source of truth for the exercise-01 budget. Update this with the doc.
version: 1
anchors:
  t0: span:vad.endpoint:end
  t1: event:playback.first_frame
targets_ms:
  vad_endpoint:
    p50_max: 300
    p95_max: 500
  stt_final_commit:
    p50_max: 150
    p95_max: 300
  llm_ttft:
    p50_max: 300
    p95_max: 600
  tts_ttfb:
    p50_max: 200
    p95_max: 450
  llm_tts_overlap_ms:
    p50_max: 300        # tts.first_audio - llm.first_token
    p95_max: 500
  mouth_to_mouth:
    p50_max: 900
    p95_max: 1800
# Which checks are enforced vs reported-only. Soft at first; tighten over time.
enforce:
  - vad_endpoint
  - llm_ttft
  - tts_ttfb
  - llm_tts_overlap_ms
  - mouth_to_mouth
report_only: []
# Overhead budget: how much the test harness itself may add.
harness_overhead_ms_max: 15
# Repeat count — gate needs at least this many samples before asserting p95.
sample_count: 50
```

Why these numbers differ from exercise-01's "real" budget: the harness uses **stub** vendors (see §2.2) that have fixed, short latencies. The targets here bound the *pipeline overhead* and *overlap correctness*, not real-vendor TTFT. Real-vendor targets live in the canary gate (§2.6).

### 2.2 Stub vendors — deterministic, tunable, cheap

```python
# tests/fixtures/stubs.py
import asyncio
from dataclasses import dataclass

@dataclass
class StubConfig:
    stt_final_delay_ms: int = 60
    llm_ttft_ms: int = 80
    llm_token_interval_ms: int = 20
    llm_total_tokens: int = 40
    tts_ttfb_ms: int = 50
    tts_frame_interval_ms: int = 20
    tts_total_frames: int = 30
    vad_trailing_silence_ms: int = 220

class StubStt:
    def __init__(self, cfg): self.cfg = cfg
    async def stream(self, audio):
        # partial after first frame, final after final_delay_ms
        yield {"kind": "partial", "text": "h"}
        await asyncio.sleep(self.cfg.stt_final_delay_ms / 1000)
        yield {"kind": "final", "text": "hello"}

class StubLlm:
    def __init__(self, cfg): self.cfg = cfg
    async def stream(self, messages, **kwargs):
        await asyncio.sleep(self.cfg.llm_ttft_ms / 1000)
        for i in range(self.cfg.llm_total_tokens):
            yield type("Ev", (), {"type": "content.delta",
                                  "delta": " word." if i % 4 == 3 else " word"})()
            if i < self.cfg.llm_total_tokens - 1:
                await asyncio.sleep(self.cfg.llm_token_interval_ms / 1000)

class StubTts:
    def __init__(self, cfg): self.cfg = cfg
    async def stream(self, text, format="pcm_16000"):
        await asyncio.sleep(self.cfg.tts_ttfb_ms / 1000)
        for _ in range(self.cfg.tts_total_frames):
            yield b"\x00" * 320        # 20 ms @ 16 kHz 16-bit mono
            await asyncio.sleep(self.cfg.tts_frame_interval_ms / 1000)
```

Rationale:

- **Deterministic.** Every parameter is explicit; no jitter, no real network. Variance between runs is bounded by `asyncio` scheduling slop (~1–5 ms).
- **Tunable.** Tests can crank one parameter at a time to assert specific invariants ("does lowering LLM TTFT also lower mouth-to-mouth").
- **Mirrors vendor shapes.** Not the exact SDK — the real vendor adapters sit above these — but the same iterator/event shape, so the pipeline code is unchanged.

### 2.3 In-memory OTEL span collector

The gate reads spans directly from the process, not from a backend. In-memory exporter:

```python
# tests/fixtures/telemetry.py
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter

def install_in_memory_tracer():
    exporter = InMemorySpanExporter()
    provider = TracerProvider()
    provider.add_span_processor(SimpleSpanProcessor(exporter))
    trace.set_tracer_provider(provider)
    return exporter
```

`SimpleSpanProcessor` is the right choice here because the test wants to see every span immediately after end; `BatchSpanProcessor` adds latency and non-determinism.

### 2.4 The pytest gate

```python
# tests/test_latency_budget.py
import asyncio
import statistics
import yaml
import pytest
from pathlib import Path

from app.pipeline import run_turn
from tests.fixtures.stubs import StubConfig, StubStt, StubLlm, StubTts
from tests.fixtures.telemetry import install_in_memory_tracer

BUDGET = yaml.safe_load(Path("budget.yaml").read_text())
SAMPLE_COUNT = BUDGET["sample_count"]

def legs_from_spans(spans):
    """Walk a single-turn trace and extract per-leg durations (ns)."""
    by_name = {s.name: s for s in spans}
    events = {}
    for s in spans:
        for ev in s.events:
            events[ev.name] = (ev.timestamp, s.start_time)

    def span_ms(n):
        s = by_name[n]
        return (s.end_time - s.start_time) / 1e6

    def event_offset_ms(ev, from_span):
        ts, _ = events[ev]
        return (ts - by_name[from_span].start_time) / 1e6

    return {
        "vad_endpoint": span_ms("vad.endpoint"),
        "stt_final_commit": span_ms("stt.stream"),
        "llm_ttft": event_offset_ms("llm.first_token", "llm.generate"),
        "tts_ttfb": event_offset_ms("tts.first_audio", "tts.synthesize"),
        "llm_tts_overlap_ms": (events["tts.first_audio"][0] - events["llm.first_token"][0]) / 1e6,
        "mouth_to_mouth": (events["playback.first_frame"][0] - events["vad.endpoint"][0]) / 1e6,
    }

@pytest.mark.asyncio
async def test_latency_budget():
    exporter = install_in_memory_tracer()
    cfg = StubConfig()
    samples = []
    for i in range(SAMPLE_COUNT):
        exporter.clear()
        await run_turn(
            call_id=f"test-{i}",
            turn_idx=0,
            user_text="hello",
            stt=StubStt(cfg),
            llm=StubLlm(cfg),
            tts=StubTts(cfg),
        )
        spans = exporter.get_finished_spans()
        samples.append(legs_from_spans(spans))

    report = {}
    for leg, targets in BUDGET["targets_ms"].items():
        values = sorted(s[leg] for s in samples)
        p50 = statistics.median(values)
        p95 = values[int(len(values) * 0.95) - 1]
        report[leg] = {"p50": p50, "p95": p95}
        if leg in BUDGET["enforce"]:
            assert p50 <= targets["p50_max"], (
                f"{leg} p50 {p50:.1f}ms > budget {targets['p50_max']}ms")
            assert p95 <= targets["p95_max"], (
                f"{leg} p95 {p95:.1f}ms > budget {targets['p95_max']}ms")

    # Write a JSON artifact for the CI run.
    Path("artifacts").mkdir(exist_ok=True)
    Path("artifacts/latency-budget-report.json").write_text(
        __import__("json").dumps(report, indent=2))
```

Design notes:

- **Assertions use budget-in-code, not inline literals.** The YAML file is the source of truth.
- **p95 from sorted index.** For a 50-sample run, index 47 (`int(50*0.95)-1`) is a reasonable p95; small-sample p95 is noisy, which is why `sample_count` is in the budget file and should be raised to 200+ if the CI machine can afford it.
- **JSON artifact.** CI uploads this; a dashboard job graphs it over time to catch slow regressions that don't cross the hard threshold.
- **No sleeps in the test body.** Everything is driven by the stub timings.

### 2.5 GitHub Actions workflow

```yaml
# .github/workflows/latency-budget.yml
name: latency-budget
on:
  pull_request:
    paths:
      - "app/**"
      - "tests/**"
      - "budget.yaml"
      - "modules/mod-109-latency-budget-architecture/**"
  push:
    branches: [main]

jobs:
  budget-gate:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install deps
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt -r requirements-dev.txt
      - name: Run latency budget gate
        run: pytest tests/test_latency_budget.py -v
      - name: Upload report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: latency-budget-report
          path: artifacts/latency-budget-report.json
      - name: Fail on report missing
        run: test -s artifacts/latency-budget-report.json
```

Two decisions:

- **`timeout-minutes: 10`.** 50 samples × ~400 ms per turn = 20 s of pipeline, plus overhead. 10 min is a loose ceiling that still catches an infinite loop fast.
- **`if: always()` on upload.** When the test fails, we still want the report uploaded so a human can see *which leg* failed and by how much.

### 2.6 What this gate doesn't catch — and the complementary canary

Because vendors are stubbed, this gate misses:

- Real vendor TTFT regressions.
- DNS / TLS cold-start on fresh pods.
- Vendor-region drift (the thing exercise-04 is about).
- Cold-start LLM warmup.

For those, add a **canary**: a separate job that runs every 15 minutes against staging with **real** vendor clients, collects the same per-leg numbers, and alerts on a per-leg budget *with wider targets* that account for vendor variability. Tail-sampled OTEL (from exercise-02) is what the canary reads. The canary never blocks merges; it opens tickets.

### 2.7 Keeping the budget doc and the YAML in sync

A single YAML file is authoritative, but the doc is what humans read. Add a top-of-doc note in `exercise-01/SOLUTION.md`: "the numbers in §2.2 are generated from `budget.yaml` at <commit-sha>; don't edit the table — edit the YAML and regenerate." Or go the other way and let the doc be authoritative and have a lint check that the YAML matches it.

Either direction works; the only failure mode that matters is **two sources of truth**.

### 2.8 Governance bridge — why the gate matters

A latency regression that flips a voice-agent product from "feels human" to "feels broken" is also a **product-safety** regression: callers interpret the agent as broken, abandon the call, and the user population shifts away from the product. NIST AI RMF ("Measure" and "Manage" functions) calls for pre-deployment measurement of the metrics that materially affect user outcomes. A CI gate is the concrete implementation of "measure before release" for the latency metric that users are most sensitive to. OWASP ML Top 10's LLM10 ("overreliance") also brushes this surface: if users overestimate the agent's responsiveness and interrupt at 300 ms (because yesterday's build was that fast), today's 800 ms build will repeatedly trigger barge-in loops.

## 3. Validation steps

1. **Run the gate green locally.** `pytest tests/test_latency_budget.py -v` with the stub config above produces a passing run and a JSON report. All measured values should sit well under the YAML targets.
2. **Break a leg deliberately.** Raise `StubLlm`'s `llm_ttft_ms` to 500 and confirm the gate fails with a clear message pointing at `llm_ttft`.
3. **Test overlap inversion.** Replace the streaming graph with a serial graph (await the LLM fully before calling TTS). Confirm `llm_tts_overlap_ms` becomes large positive and the gate fails.
4. **Test harness overhead.** Run an empty pipeline (all stubs set to 0 ms) with the same OTEL setup and confirm `mouth_to_mouth` ≤ `harness_overhead_ms_max`. If the harness itself costs > 15 ms, your OTEL setup is wrong.
5. **CI dry-run.** Push a throwaway PR; confirm the workflow runs, produces the artifact, and that the artifact is uploaded on both success and failure.
6. **Budget-change drill.** Edit `budget.yaml` to tighten one target; confirm the gate immediately reflects it without any code change.
7. **Canary cross-check.** Compare the gate's per-leg report against the canary's real-vendor numbers from the same PR; confirm the gate's overlap metric is close to the canary's (overlap is vendor-independent in a well-streaming graph).
8. **Sample-count sweep.** Run with `sample_count` at 10, 50, 200; confirm the gate's p95 stabilizes (within ±10 ms) at 50 and more.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Budget-in-code | 15 % | Thresholds live in a versioned YAML; test reads them, not inline | A lint check keeps doc and YAML in sync |
| Deterministic stubs | 15 % | Vendors stubbed with tunable, repeatable timings | Stubs mirror real SDK shapes for drop-in replacement |
| In-process OTEL collection | 10 % | In-memory exporter; `SimpleSpanProcessor` | Overhead measured ≤ 15 ms per turn |
| Per-leg extraction | 15 % | Events (`llm.first_token`, `tts.first_audio`) used for first-X timings | Overlap metric computed and asserted |
| Threshold enforcement | 10 % | p50 **and** p95 enforced on required legs | Report-only mode for soft legs documented |
| CI integration | 15 % | GitHub Actions / equivalent runs on PR; artifact uploaded | Run on `paths` so it only triggers for relevant diffs |
| Honest about gaps | 10 % | Doc names what the gate doesn't catch | Canary design included |
| Sample count justified | 10 % | `sample_count` ≥ 50; stabilization shown in validation | Historical trend graph wired to the artifact |

Below 70 % is a rewrite. Most common failure: hard-coded thresholds inside the test file, which drift from the doc within a month.

## 5. Common mistakes

- **Using real vendors in the gate.** Variance makes every merge a coin flip. Keep real vendors in the canary.
- **No p95 threshold.** Only asserting p50 lets tail regressions through.
- **`BatchSpanProcessor` in tests.** Adds non-determinism (export timing); use `SimpleSpanProcessor`.
- **Sampling spans.** Tests must have 100% trace capture; sampling belongs in production.
- **Hard-coded span names.** When a developer renames a span in production code, the gate silently passes because the span is "not present." Assert span presence first, duration second.
- **Measuring from `run_turn` entry, not from `vad.endpoint` end.** Function entry is not t₀; fix this before the gate is meaningful.
- **Ignoring stub event scheduling slop.** `asyncio.sleep(0.02)` is approximate. Budget values should leave ~5–10 ms of headroom above the stub timings; if targets are set at exactly the stub values, the gate flakes.
- **No artifact.** When the gate fails on CI, developers need to see *which leg* failed and by how much without re-running locally. Upload the JSON.
- **Running on every push regardless of paths.** Wastes CI; makes developers ignore the signal. Scope the trigger.
- **One sample per PR.** Tail numbers from 1 sample are meaningless. Minimum 50 samples.

## 6. References

Primary standards and tools:

- OpenTelemetry Python SDK — `https://opentelemetry.io/docs/languages/python/`
- OpenTelemetry InMemorySpanExporter — `https://opentelemetry-python.readthedocs.io/en/latest/sdk/trace.html#opentelemetry.sdk.trace.export.in_memory_span_exporter.InMemorySpanExporter`
- OpenTelemetry Semantic Conventions — `https://opentelemetry.io/docs/specs/semconv/`
- OpenTelemetry GenAI semantic conventions — `https://opentelemetry.io/docs/specs/semconv/gen-ai/`
- pytest — `https://docs.pytest.org/`
- pytest-asyncio — `https://pytest-asyncio.readthedocs.io/`
- GitHub Actions documentation — `https://docs.github.com/en/actions`
- YAML 1.2 — `https://yaml.org/spec/1.2.2/`

Governance / risk anchors:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises (this gate exists only because they do):

- exercise-01 — Mouth-to-mouth budget — authoritative source for the numbers in `budget.yaml`
- exercise-02 — OpenTelemetry spans — the span tree this gate reads
- exercise-03 — Streaming graph — the pipeline under test; overlap metric comes from here
- exercise-04 — Regional design — the canary complements this gate for cross-region drift

Practitioner implementation examples:

- Pipecat test harness patterns — `https://docs.pipecat.ai/`
- LiveKit Agents test utilities — `https://docs.livekit.io/agents/`

Source policy note. API surface for the OpenTelemetry Python SDK (particularly around `InMemorySpanExporter` import paths) has moved across minor releases; pin versions in your lockfile and re-check the import path at setup time.
