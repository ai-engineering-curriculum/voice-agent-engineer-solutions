# exercise-07 — Read WebRTC Stats and Triage a Degrading Call — Reference Solution

## 1. Solution overview

Every WebRTC stack exposes a `getStats()` surface that returns per-connection statistics — packet counts, jitter, loss, round-trip time, bitrate, codec, remote-report feedback. The W3C `webrtc-stats` specification defines the report types and their fields; Chromium, Firefox, and Safari all implement it (with small divergences).

A voice-agent engineer must be able to:

1. **Pull `getStats()`** from a running `RTCPeerConnection` (browser or server).
2. **Read the five core report types** (`inbound-rtp`, `outbound-rtp`, `remote-inbound-rtp`, `remote-outbound-rtp`, `candidate-pair`) and know which fields matter for voice.
3. **Derive the four voice-relevant signals**: loss rate, jitter, round-trip time, audio-level trend.
4. **Follow a triage playbook** that maps symptoms to likely causes (network path, codec, VAD, SFU, agent-side TTS).

This solution gives:

- A field-by-field cheat-sheet for the five report types.
- A compact browser-side stats monitor that computes loss, jitter, RTT, and bitrate over a rolling 5-second window and emits a `degradation_level` signal.
- A six-symptom triage playbook mapped to causes and probes.
- A worked example — reading a captured stats snapshot of a degrading call and writing the one-paragraph postmortem.
- Rubric, common mistakes, references.

The exercise is to **triage**, not just to read values. Pulling a stats blob into Datadog is cheap; translating "P95 jitter is 180 ms" into "probable cause: TURN relay path got rehomed to a slower region" is the skill.

<!-- verify-at-runtime: the `webrtc-stats` W3C spec adds fields release-to-release; check https://www.w3.org/TR/webrtc-stats/ for the current set when you run the exercise. Some fields called out here (jitterBufferDelay, roundTripTime, retransmittedPacketsSent) are not uniformly available across browsers. -->

## 2. Implementation

### 2.1 The five report types a voice agent cares about

| Report `type` | Emitted by | What it tells you |
|---|---|---|
| `inbound-rtp` (kind=audio) | The receiver | What *you* are receiving. Counters: `bytesReceived`, `packetsReceived`, `packetsLost`, `jitter` (seconds), `jitterBufferDelay`, `concealedSamples`, `insertedSamplesForDeceleration`, `removedSamplesForAcceleration`, `audioLevel`, `totalAudioEnergy`. |
| `outbound-rtp` (kind=audio) | The sender | What *you* are sending. Counters: `bytesSent`, `packetsSent`, `retransmittedPacketsSent` (rare for audio), `targetBitrate`, `headerBytesSent`. |
| `remote-inbound-rtp` | The remote end, reported back via RTCP | What the *remote* is receiving from you — this is how you detect a one-way problem. Carries `packetsLost`, `fractionLost`, `jitter`, `roundTripTime` (RFC 3550 §6.4.1 calculation). |
| `remote-outbound-rtp` | The remote end, reported back via RTCP | What the remote is *sending to you* according to the remote end. Lets you cross-check against your `inbound-rtp`. |
| `candidate-pair` | ICE | The active path. `currentRoundTripTime`, `availableOutgoingBitrate`, `bytesSent/Received`, `nominated:true`, `state:"succeeded"`, local/remote candidate IDs linking to `local-candidate`/`remote-candidate` reports (which carry transport type: UDP/TCP/TLS, host/srflx/prflx/relay). |

Other report types (`codec`, `transport`, `local-candidate`, `remote-candidate`) are lookups you follow by `id`. `codec` is where you confirm Opus is active; `local-candidate.candidateType` is how you know you're on TURN relay vs. direct.

### 2.2 The four voice-relevant signals

Compute these from the raw reports; everything else is derivative.

| Signal | Formula | Red threshold (production) |
|---|---|---|
| **Fraction packets lost (inbound)** | `(packetsLost_now - packetsLost_prev) / ((packetsReceived_now - packetsReceived_prev) + (packetsLost_now - packetsLost_prev))` | > 3 % sustained for 5 s is audible; > 10 % is bad |
| **Jitter (inbound, seconds)** | `jitter` field directly | > 30 ms is audible; jitter buffer compensates up to its depth (~80–200 ms) |
| **Round-trip time** | `candidate-pair.currentRoundTripTime` *or* `remote-inbound-rtp.roundTripTime` | > 250 ms adds perceptible lag to the voice loop |
| **Audio-level trend (inbound)** | Compare `totalAudioEnergy` delta or `audioLevel` samples against a baseline | Flat near zero for > 2 s with positive packet rate = "you're receiving silence" |

The fifth signal — bandwidth — matters more for video. For audio Opus at 32 kbps, bandwidth is almost never the failing constraint; loss and jitter are.

### 2.3 Browser-side rolling monitor

```js
// stats-monitor.js — pull getStats on an interval and compute voice signals.

export class VoiceStatsMonitor {
  constructor(pc, { intervalMs = 1000, windowS = 5 } = {}) {
    this.pc = pc;
    this.intervalMs = intervalMs;
    this.window = Math.max(1, Math.ceil(windowS * 1000 / intervalMs));
    this.samples = [];
    this.timer = null;
    this.listeners = new Set();
  }

  start() { this.timer = setInterval(() => this.tick(), this.intervalMs); }
  stop()  { clearInterval(this.timer); this.timer = null; }

  onSignal(cb) { this.listeners.add(cb); return () => this.listeners.delete(cb); }

  async tick() {
    const stats = await this.pc.getStats();
    let inbound, outbound, remoteInbound, pair, codec, localCand;
    stats.forEach((r) => {
      if (r.type === 'inbound-rtp' && r.kind === 'audio') inbound = r;
      if (r.type === 'outbound-rtp' && r.kind === 'audio') outbound = r;
      if (r.type === 'remote-inbound-rtp' && r.kind === 'audio')
        remoteInbound = r;
      if (r.type === 'candidate-pair' && r.nominated && r.state === 'succeeded')
        pair = r;
    });
    if (!inbound || !pair) return;
    if (inbound.codecId)
      codec = stats.get(inbound.codecId);
    if (pair.localCandidateId)
      localCand = stats.get(pair.localCandidateId);

    const sample = {
      t: Date.now(),
      inboundPacketsReceived: inbound.packetsReceived ?? 0,
      inboundPacketsLost: inbound.packetsLost ?? 0,
      inboundBytesReceived: inbound.bytesReceived ?? 0,
      jitter: inbound.jitter ?? 0,
      jitterBufferDelay: inbound.jitterBufferDelay ?? 0,
      audioLevel: inbound.audioLevel ?? 0,
      totalAudioEnergy: inbound.totalAudioEnergy ?? 0,
      concealedSamples: inbound.concealedSamples ?? 0,
      totalSamplesReceived: inbound.totalSamplesReceived ?? 0,
      outboundPacketsSent: outbound?.packetsSent ?? 0,
      outboundBytesSent: outbound?.bytesSent ?? 0,
      remoteFractionLost: remoteInbound?.fractionLost ?? 0,
      remoteJitter: remoteInbound?.jitter ?? 0,
      remoteRtt: remoteInbound?.roundTripTime ?? pair.currentRoundTripTime,
      pairRtt: pair.currentRoundTripTime,
      candidateType: localCand?.candidateType,
      codec: codec?.mimeType,
      transportProtocol: localCand?.protocol,
    };

    this.samples.push(sample);
    if (this.samples.length > this.window) this.samples.shift();
    if (this.samples.length < 2) return;

    const first = this.samples[0];
    const last = this.samples[this.samples.length - 1];
    const dPktsRcv = last.inboundPacketsReceived - first.inboundPacketsReceived;
    const dPktsLost = last.inboundPacketsLost - first.inboundPacketsLost;
    const inboundLossRate =
      dPktsRcv + dPktsLost > 0 ? dPktsLost / (dPktsRcv + dPktsLost) : 0;

    const concealed =
      last.concealedSamples - first.concealedSamples;
    const totalSamples =
      last.totalSamplesReceived - first.totalSamplesReceived;
    const concealmentRate = totalSamples > 0 ? concealed / totalSamples : 0;

    const level = this.degradationLevel({
      inboundLossRate,
      jitter: last.jitter,
      rtt: last.pairRtt,
      concealmentRate,
      inboundBytesReceived: last.inboundBytesReceived - first.inboundBytesReceived,
      candidateType: last.candidateType,
    });

    const signal = {
      sample: last,
      inboundLossRate,
      concealmentRate,
      degradationLevel: level,
    };
    this.listeners.forEach((cb) => cb(signal));
  }

  degradationLevel(s) {
    // 0 clean / 1 noisy / 2 degraded / 3 unusable
    if (s.inboundBytesReceived === 0) return 3;        // media black-hole
    if (s.inboundLossRate > 0.1 || s.jitter > 0.1) return 3;
    if (s.inboundLossRate > 0.03 || s.jitter > 0.05 || s.rtt > 0.4) return 2;
    if (s.inboundLossRate > 0.01 || s.jitter > 0.03 || s.concealmentRate > 0.02)
      return 1;
    return 0;
  }
}
```

Usage:

```js
const mon = new VoiceStatsMonitor(pc);
mon.onSignal((s) => {
  console.log('voice', s.degradationLevel, s);
});
mon.start();
```

For server-side agents (LiveKit worker, Pipecat worker, aiortc), the equivalent API is `pc.get_stats()` in `aiortc` / `pion.GetStats()` in Pion; the field names follow the same spec.

### 2.4 Symptom-to-cause triage playbook

| Symptom | Dominant signal | Likely cause | First probe |
|---|---|---|---|
| **Complete silence after connect** | `inboundBytesReceived === 0` but ICE `state:"succeeded"` | SDP `c=` line pointed at private IP (NAT/SBC rewrite failed) — see exercise-04 | Check `local-candidate.address` against the IP the remote actually sees you at; `tcpdump` the RTP port. |
| **Robotic / choppy audio** | `inboundLossRate > 3 %`, `concealedSamples / totalSamples > 3 %` | Network loss. Either Wi-Fi flaking, cross-continent link, or the SFU is overloaded | Compare `local-candidate.candidateType`: if `relay`, TURN path is in play. Flip to a closer TURN. Check SFU CPU. |
| **Lag that gets worse over time** | RTT rising; jitter bounded | Buffer bloat on an intermediate hop; path congestion | `mtr` to the SFU IP; if a hop's latency is climbing, you have congestion at that hop. Enable TWCC-based pacing. |
| **One side hears the other, but not vice versa** | Our `inbound-rtp` healthy; `remote-inbound-rtp.fractionLost` high | Asymmetric network / NAT / asymmetric TURN | Compare the two candidate-pair `local-candidate` → `remote-candidate` transports. Force relay on both; test. |
| **Stuttering only during high TTS activity** | Outbound audio spikes, `outbound-rtp.retransmittedPacketsSent` elevated | Bandwidth-limited uplink; TTS is outpacing the pipe | Reduce `maxaveragebitrate` on Opus; measure `availableOutgoingBitrate` on the candidate-pair. |
| **Random 2–3 s silence gaps** | `jitterBufferDelay` spikes; `insertedSamplesForDeceleration` grows | Jitter overrun + jitter buffer resync | Check per-packet inter-arrival distribution; investigate WiFi roaming on client side. |
| **Call sounds muffled from the start** | Codec report `mimeType` is not `audio/opus` | Negotiation fell back to G.711 (or similar) | Dump SDP; confirm Opus pinning worked (see exercise-01). |
| **ICE fails on some networks** | `candidate-pair.state` never reaches `succeeded` | Blocked UDP, no TURN, or bad credentials | Force `iceTransportPolicy: 'relay'`; check TURN logs; see exercise-03 TURN posture. |
| **Audio level is flat zero but packets flow** | `audioLevel ≈ 0` with normal `packetsReceived` | The far end is muted / sending DTX silence / NaN encoder | Request remote-mic health; if DTX was enabled upstream, disable it (see exercise-01). |

### 2.5 A worked triage — captured snapshot

**Snapshot summary (from a call the support desk flagged):**

```
candidate-pair:   state=succeeded, nominated=true,
                  currentRoundTripTime=0.312
local-candidate:  candidateType=relay, protocol=udp
inbound-rtp:      kind=audio, packetsReceived=36812,
                  packetsLost=1412, jitter=0.058,
                  concealedSamples=22014, totalSamplesReceived=36400000,
                  codecId→audio/opus
outbound-rtp:     kind=audio, packetsSent=35987
remote-inbound-rtp: fractionLost=0.08, roundTripTime=0.335
```

**Computed signals:**

- Inbound loss: `1412 / (36812 + 1412) = 3.7 %`.
- Jitter: `58 ms` — above the 30 ms audibility threshold.
- Concealment: `22014 / 36400000 = 0.06 %` — the buffer is masking well.
- RTT: `312 ms` on candidate-pair, `335 ms` on remote-inbound — agrees.
- Candidate: `relay` — call is on TURN.
- Codec: Opus — good.

**Postmortem.**

*What the user heard.* Robotic, intermittently choppy audio with a perceptible delay.

*Root cause.* Call pathing is on TURN relay, cross-regional (RTT 312 ms). Loss is 3.7 % sustained — above the "audible" threshold. The jitter buffer is concealing well (concealment only 0.06 %) which is why the audio isn't *gone* — but 58 ms jitter + 3.7 % loss on a long relay hop is the picture of "TURN region is distant and congested." Codec and ICE are healthy; this is a path problem, not a protocol problem.

*Fix.* Move the user to a nearer TURN region (geo-DNS on the TURN hostname; or an in-region relay). As a tactical workaround, cap Opus outbound at 24 kbps to reduce the loss-probability per packet, and enable Opus inband FEC if not already on.

*Prevention.* Alert when a session's `candidate-pair.currentRoundTripTime > 200 ms` for more than 5 s — it correlates strongly with relay-region misalignment.

This shape — **signals → inference → fix → prevention** — is the one-paragraph postmortem reviewers want to see.

### 2.6 Logging strategy

- Emit a stats sample per second per call. For a 100-call-concurrent agent that's 100 samples/s → 360 k samples/hr. Keep 7 days warm, longer cold.
- Tag samples with: call SID, user identity, SFU region, candidate type, codec, remote region (resolved from TURN or inferred).
- Compute degradation level per sample server-side as well (not just client-side), so the rollup is regional and not single-client.
- Dashboard: per-region P50/P95 of loss, jitter, RTT, concealment. Overlay with deployment events; most degradations correlate with a recent deploy or a recent region change.

## 3. Validation steps

1. **Pull a baseline stats blob** from a clean local call. Confirm every report type listed in §2.1 is present. Confirm no NaN/undefined in the first page of fields you read.
2. **Field cross-check.** Confirm `inbound-rtp.codecId` resolves to a `codec` report with `mimeType = "audio/opus"`. Confirm `candidate-pair.localCandidateId` resolves to a `local-candidate` report.
3. **Signal computation under load.** Simulate loss with `tc qdisc add dev <iface> root netem loss 5%` (Linux) or the browser DevTools throttling. Confirm the monitor reports `inboundLossRate ≈ 0.05` within the 5 s window.
4. **Signal computation with jitter.** `tc qdisc ... netem delay 100ms 50ms distribution normal`. Confirm `jitter` in the stats climbs to ~50 ms. Confirm the monitor flags `degradationLevel >= 2`.
5. **TURN path test.** Force `iceTransportPolicy: 'relay'`. Confirm `local-candidate.candidateType === 'relay'`. Confirm RTT is noticeably higher than a direct path.
6. **Symmetric check.** Compare `inbound-rtp.packetsLost` on your side to `remote-inbound-rtp.packetsLost`. The two numbers describe different directions; a big asymmetry is a clue.
7. **Degradation alert.** Trigger each row in the playbook deliberately (loss, jitter, RTT spike, bandwidth cap). Confirm the monitor fires the expected `degradationLevel` and log line.
8. **Postmortem drill.** Capture a 60 s of stats during a known-bad run. Write the signals-inference-fix-prevention paragraph. Have someone else read only the stats and write theirs. Compare.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Report types known | 15 % | Candidate names `inbound-rtp`, `outbound-rtp`, `remote-inbound-rtp`, `candidate-pair` and the key fields for voice | Correctly distinguishes `remote-inbound-rtp` (RTCP RR echo) from `inbound-rtp` (local receiver) |
| Signal derivation | 20 % | Loss rate, jitter, RTT, concealment ratio computed correctly from counters | Also uses `jitterBufferDelay` and `audio-level` to detect silence-with-packets |
| Monitor implementation | 20 % | Working rolling window with 5 s horizon; emits a level 0–3 signal | Handles stats-field absence (Safari misses some fields) without throwing |
| Triage playbook | 20 % | At least 6 symptoms mapped to causes and probes | Each row backed by a specific `getStats()` field combination, not a vibe |
| Worked postmortem | 15 % | Signals → root cause → fix → prevention paragraph from a real snapshot | Prevention includes an alerting threshold the candidate can justify |
| Logging/dashboard | 10 % | Candidate names which fields they would export and at what cadence | Regional dashboard mock; retention policy tied to on-call window |

Below 70 % is a fail-and-redo. The most common sub-70 failure is a monitor that looks good on the sunny path but misattributes causes under load (e.g., blames network loss when the real signal was DTX-driven silence).

## 5. Common mistakes

- **Reading `jitter` as milliseconds.** It is **seconds** (float) in the W3C stats spec. `0.058` is 58 ms. Chrome's `webrtc-internals` plot is in ms, which causes the units-confusion bug.
- **Treating `inbound-rtp.packetsLost` as "packets lost in the last second."** It is a monotonic cumulative counter. Always diff.
- **Confusing `remote-inbound-rtp` with `inbound-rtp`.** They describe *opposite directions*. `inbound-rtp` is what you received; `remote-inbound-rtp` is what the other side reports to have received from you via RTCP RR.
- **Using `candidate-pair` without checking `state` and `nominated`.** Multiple pairs exist during ICE; only the nominated, succeeded one is the active path.
- **Not resolving `codecId`.** The `codecId` is a reference into a `codec` report, not a human-readable string. Read `codec.mimeType` to learn whether Opus is active.
- **Alerting on single-sample spikes.** Loss is bursty; one 10 % sample is normal. Alert on the rolling 5 s average sustained.
- **Attributing choppy audio to codec when it's loss.** Opus at 24+ kbps on a clean link sounds great; at 3 %+ sustained loss it sounds robotic. Fix the path, not the codec.
- **Ignoring `concealedSamples`.** When the jitter buffer conceals, audio is smoothed but you lose intelligibility for consonants. Rising concealment with flat loss is the signature of jitter rather than loss.
- **Measuring RTT only from `candidate-pair.currentRoundTripTime`.** Chromium updates it from STUN keepalives, which can lag. Cross-check with `remote-inbound-rtp.roundTripTime` which comes from RTCP.
- **Blaming the SFU for a one-way audio problem.** One-way almost always means SDP/NAT on the direction that went dark. Compare the two sides' `inbound-rtp.bytesReceived`.
- **Pulling `getStats()` at 50 Hz.** Browsers rate-limit; also, it's pointless for voice. 1 Hz is enough.
- **Forgetting Safari gaps.** Safari does not expose every field in the W3C spec yet. Monitor code must be defensive about missing fields.
- **Storing raw stats with PII in server logs.** Candidate identifiers (`candidate.address`) include IPs; treat as sensitive and apply your log-redaction policy.

## 6. References

Primary — standards:

- W3C `webrtc-stats` — Identifiers for WebRTC's Statistics API — `https://www.w3.org/TR/webrtc-stats/`
- W3C `webrtc` — WebRTC spec (`RTCPeerConnection.getStats`) — `https://www.w3.org/TR/webrtc/`
- RFC 3550 — RTP (RTCP RR calculations used in `remote-inbound-rtp`) — `https://datatracker.ietf.org/doc/html/rfc3550`
- RFC 3611 — RTCP Extended Reports (XR) — `https://datatracker.ietf.org/doc/html/rfc3611`
- RFC 7587 — RTP Payload for Opus (inband FEC rationale) — `https://datatracker.ietf.org/doc/html/rfc7587`
- RFC 8285 — RTP header extensions (audio-level, transport-wide CC) — `https://datatracker.ietf.org/doc/html/rfc8285`
- RFC 6464 — Audio Level Header Extension — `https://datatracker.ietf.org/doc/html/rfc6464`
- Opus RFC 6716 — `https://datatracker.ietf.org/doc/html/rfc6716`
- Transport-wide congestion control draft — `https://datatracker.ietf.org/doc/html/draft-holmer-rmcat-transport-wide-cc-extensions`

Browser documentation:

- MDN — `RTCPeerConnection.getStats()` — `https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/getStats`
- MDN — WebRTC Statistics API — `https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Statistics`
- Chrome `webrtc-internals` — `https://webrtc.org/getting-started/testing`
- Firefox `about:webrtc` — built-in URL
- Pion `GetStats` — `https://pkg.go.dev/github.com/pion/webrtc/v4`
- aiortc stats — `https://aiortc.readthedocs.io/`

Vendor documentation:

- LiveKit session stats — `https://docs.livekit.io/`
- Twilio media stats / insights — `https://www.twilio.com/docs/voice/voice-insights`

Standards / policy anchors referenced indirectly:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source policy note. `webrtc-stats` field names and availability vary by browser release; all specific field names in this reference carry `<!-- verify-at-runtime: ... -->` and should be re-checked against the current W3C editor's draft and MDN before quoting externally. The red-threshold numbers in §2.2 are operational conventions drawn from the voice-agent engineering literature; calibrate against your own user panel.
