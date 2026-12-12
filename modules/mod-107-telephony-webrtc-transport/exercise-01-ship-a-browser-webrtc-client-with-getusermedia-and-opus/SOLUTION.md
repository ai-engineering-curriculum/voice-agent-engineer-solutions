# exercise-01 — Ship a Browser WebRTC Client with `getUserMedia` and Opus — Reference Solution

## 1. Solution overview

This exercise builds the **client half of a voice agent**: a browser page that captures microphone audio with `getUserMedia`, negotiates an Opus-only WebRTC session with a backend (an SFU, a bot server, or an aggregator), and plays back the remote audio track. In a voice-agent stack, this is the piece that sits in front of the user; everything downstream (STT, LLM, TTS, the SFU/MCU, the SIP gateway) assumes that this piece delivers a clean Opus/RTP stream and that it does not silently fall back to another codec.

The three things an engineer must get right:

1. **Capture correctly.** `getUserMedia` constraints that match what the downstream stack expects (sample rate, channel count, echo-cancellation, noise-suppression, auto-gain-control). WebRTC lets the browser *decide* a lot by default; a voice agent needs those decisions to be explicit.
2. **Negotiate Opus explicitly.** WebRTC's audio-codec default *is already Opus* in every mainstream browser (W3C `webrtc` §5.1 / RFC 7874 recommends Opus and G.711 as MTI codecs), but the exercise is to prove it via the SDP, remove the G.711/CN/telephone-event fallback where appropriate, and set the right `fmtp` parameters (`stereo=0`, `useinbandfec=1`, `usedtx=0|1`, `maxaveragebitrate`). Codec drift here is a top-N cause of "quality got weirdly bad after a release" incidents.
3. **Wire up perfect-negotiation + ICE.** The client must survive renegotiation (video added, tracks replaced, holds), connection restarts, and TURN-only networks.

This solution gives:

- A minimal, runnable `index.html` + `app.js` (plain ES modules — no framework) that captures mic audio, publishes an Opus-only offer, applies the server's answer, and plays the returned track.
- A step-by-step narration of the JS WebRTC API calls, in production terms.
- SDP mutators (both the modern `RTCRtpTransceiver.setCodecPreferences` path and the legacy string-mangling path) that pin Opus and set fmtp.
- Validation steps using `chrome://webrtc-internals`, `about:webrtc`, and `getStats()`.
- A rubric and a common-mistakes list.

<!-- verify-at-runtime: WebRTC browser behavior still changes release-to-release (Safari in particular). Re-check against current MDN + the W3C WebRTC specification when you run the exercise. -->

## 2. Implementation

### 2.1 HTML scaffold — `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title>mod-107 ex-01 — voice-agent WebRTC client</title>
  </head>
  <body>
    <h1>Voice agent (Opus)</h1>
    <button id="start">Start call</button>
    <button id="stop" disabled>Hang up</button>
    <audio id="remote" autoplay playsinline></audio>
    <pre id="stats"></pre>
    <script type="module" src="./app.js"></script>
  </body>
</html>
```

Three notes on the markup:

- `autoplay` on `<audio>` is required or the first inbound audio frame is dropped. On iOS Safari, autoplay of a *media-stream-sourced* element works after a user gesture (the `Start` button click); it does not work on page load. (`https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/autoplay`)
- `playsinline` is a Safari requirement for inline playback.
- The `<pre id="stats">` is the quick-and-dirty place to render `getStats()` output for the final validation step (exercise-07 builds this out properly).

### 2.2 Client — `app.js`

```js
// mod-107 ex-01 — minimal browser WebRTC client with Opus-only audio

const SIGNALING_URL = 'wss://example.com/webrtc/signaling';
// ICE servers: at minimum a STUN server; add TURN with real credentials for
// restrictive networks (symmetric NAT, corporate egress blocking UDP).
const ICE_SERVERS = [
  { urls: ['stun:stun.l.google.com:19302'] },
  // { urls: ['turn:turn.example.com:3478?transport=udp'],
  //   username: 'ephemeral', credential: 'ephemeral-password' },
];

const PREFERRED_OPUS_FMTP = {
  stereo: 0,                  // voice is mono; stereo wastes bitrate
  'sprop-stereo': 0,
  useinbandfec: 1,            // RFC 6716 inband FEC — recover from 1-packet loss
  usedtx: 0,                  // DTX off: VAD lives in the backend, not the codec
  maxaveragebitrate: 32000,   // 32 kbps mono voice is the Opus "sweet spot"
  minptime: 10,
};

let pc = null;
let localStream = null;

document.querySelector('#start').addEventListener('click', start);
document.querySelector('#stop').addEventListener('click', stop);

async function start() {
  // 1. Capture mic with explicit constraints.
  localStream = await navigator.mediaDevices.getUserMedia({
    audio: {
      channelCount: 1,          // mono — voice loop is mono end-to-end
      sampleRate: 48000,        // Opus internally resamples; 48 kHz is native
      echoCancellation: true,
      noiseSuppression: true,
      autoGainControl: true,
    },
    video: false,
  });

  // 2. Create the peer connection with ICE servers.
  pc = new RTCPeerConnection({
    iceServers: ICE_SERVERS,
    bundlePolicy: 'max-bundle',  // one ICE candidate pair for all m-lines
    rtcpMuxPolicy: 'require',    // mux RTCP on the RTP port (modern default)
  });

  // 3. Wire remote track → <audio>.
  pc.addEventListener('track', (ev) => {
    const remoteEl = document.querySelector('#remote');
    if (remoteEl.srcObject !== ev.streams[0]) {
      remoteEl.srcObject = ev.streams[0];
    }
  });

  // 4. ICE connection monitoring — surfaces TURN failures and network flaps.
  pc.addEventListener('iceconnectionstatechange', () => {
    console.log('ICE', pc.iceConnectionState);
    if (pc.iceConnectionState === 'failed') {
      pc.restartIce();
    }
  });

  // 5. Add the mic track as sendrecv so we both send and receive audio.
  const track = localStream.getAudioTracks()[0];
  const transceiver = pc.addTransceiver(track, {
    direction: 'sendrecv',
    streams: [localStream],
  });

  // 6. Pin Opus using setCodecPreferences (the modern path).
  pinOpus(transceiver);

  // 7. Create offer, apply, send to signaling.
  const offer = await pc.createOffer();
  offer.sdp = tuneOpusFmtp(offer.sdp, PREFERRED_OPUS_FMTP);
  await pc.setLocalDescription(offer);

  const answer = await signal(offer);
  await pc.setRemoteDescription(answer);

  document.querySelector('#stop').disabled = false;
  document.querySelector('#start').disabled = true;
  startStatsLoop();
}

function pinOpus(transceiver) {
  const caps = RTCRtpSender.getCapabilities('audio');
  if (!caps) return;
  const opus = caps.codecs.filter((c) => /opus/i.test(c.mimeType));
  // Order Opus first; drop G.711 (PCMU/PCMA) and CN for voice-agent clients
  // where you want to force Opus transport. Keep telephone-event only if your
  // agent needs DTMF out-of-band from a browser caller (see exercise-06).
  const dtmf = caps.codecs.filter((c) => /telephone-event/i.test(c.mimeType));
  transceiver.setCodecPreferences([...opus, ...dtmf]);
}

function tuneOpusFmtp(sdp, params) {
  // Find the first m=audio line, then its Opus payload type, then rewrite
  // (or insert) the matching a=fmtp line.
  const lines = sdp.split('\r\n');
  const audioIdx = lines.findIndex((l) => l.startsWith('m=audio'));
  if (audioIdx < 0) return sdp;
  const opusPt = findOpusPayloadType(lines, audioIdx);
  if (opusPt == null) return sdp;

  const fmtp = `a=fmtp:${opusPt} ${Object.entries(params)
    .map(([k, v]) => `${k}=${v}`)
    .join(';')}`;

  const existingIdx = lines.findIndex((l) => l.startsWith(`a=fmtp:${opusPt}`));
  if (existingIdx >= 0) {
    lines[existingIdx] = fmtp;
  } else {
    const rtpmapIdx = lines.findIndex((l) =>
      l.startsWith(`a=rtpmap:${opusPt}`),
    );
    lines.splice(rtpmapIdx + 1, 0, fmtp);
  }
  return lines.join('\r\n');
}

function findOpusPayloadType(lines, audioIdx) {
  for (let i = audioIdx + 1; i < lines.length; i++) {
    if (lines[i].startsWith('m=')) break;                // next m-section
    const m = lines[i].match(/^a=rtpmap:(\d+)\s+opus\/48000\/2/i);
    if (m) return m[1];
  }
  return null;
}

async function signal(offer) {
  // Replace with your backend transport — WebSocket, HTTPS POST, LiveKit SDK,
  // Pipecat client, etc. The protocol is opinionated per-backend; the only
  // invariant is "give the server an SDP offer, get an SDP answer back".
  const res = await fetch('/webrtc/offer', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ sdp: offer.sdp, type: offer.type }),
  });
  return await res.json();
}

async function stop() {
  for (const t of localStream?.getTracks() ?? []) t.stop();
  pc?.close();
  pc = null;
  localStream = null;
  document.querySelector('#stop').disabled = true;
  document.querySelector('#start').disabled = false;
}

function startStatsLoop() {
  const el = document.querySelector('#stats');
  setInterval(async () => {
    if (!pc) return;
    const stats = await pc.getStats();
    const lines = [];
    stats.forEach((r) => {
      if (r.type === 'outbound-rtp' && r.kind === 'audio') {
        lines.push(
          `out: ${r.bytesSent}B  ${r.packetsSent}pkt  codec=${r.codecId}`,
        );
      }
      if (r.type === 'inbound-rtp' && r.kind === 'audio') {
        lines.push(
          `in : ${r.bytesReceived}B  loss=${r.packetsLost}  jitter=${r.jitter}`,
        );
      }
    });
    el.textContent = lines.join('\n');
  }, 1000);
}
```

### 2.3 Why each config choice

- `channelCount: 1`. Voice is mono end-to-end. A stereo mic track doubles your Opus bitrate (not the quality) and breaks downstream AEC/VAD that assume mono.
- `sampleRate: 48000`. Opus is 48 kHz native (RFC 6716 §2.1.1). Lower rates work (Opus auto-downsamples) but rob you of the FEC and the full Opus VBR table.
- `echoCancellation: true`, `noiseSuppression: true`, `autoGainControl: true`. Browsers ship WebRTC-grade APM (Google's open-sourced one in Chromium, Apple's in Safari). Turn these OFF only if you run your own AEC server-side (rare; it's cheaper to let the browser do it next to the mic).
- `bundlePolicy: 'max-bundle'` + `rtcpMuxPolicy: 'require'`. Modern SFUs (LiveKit, mediasoup, Janus) require BUNDLE+RTCP-mux. You can produce an offer that works without them, but it interoperates with nothing you'd actually run in production.
- **Perfect negotiation is deferred.** The stub above assumes one offer-answer and no renegotiation. For production you need the perfect-negotiation pattern (MDN: "Establishing a connection: The WebRTC perfect negotiation pattern") so that simultaneous renegotiations don't glare-lock the two sides. Add it before shipping to real users.
- **ICE restart on `failed`.** Networks flap. `pc.restartIce()` is the one-line recovery (W3C `webrtc` §5.6).

### 2.4 Pinning Opus — modern vs legacy path

The API surface has two generations:

| Path | Available when | What it does |
|---|---|---|
| `transceiver.setCodecPreferences(codecs)` | Chromium ≥ 100, Safari ≥ 14.1, Firefox ≥ 100 | Supported on the RTCRtpTransceiver; preferred way to constrain codec order. (W3C `webrtc` §5.3) |
| SDP string mangling (regex / ordering `m=audio ... <PT list>` and deleting unwanted rtpmap/fmtp lines) | Everywhere, but ugly and easy to break | Only path left if you must support pre-2020 browsers or if you need to change parameters the API does not expose. See exercise-02. |

Use `setCodecPreferences` as the default. Fall back to SDP mangling only to set fmtp parameters not exposed via the API (e.g., `maxaveragebitrate`, `useinbandfec`), which is exactly what `tuneOpusFmtp` above does. Anything more aggressive than fmtp tuning belongs in exercise-02.

### 2.5 Opus fmtp parameters that matter for a voice agent

From RFC 7587 ("RTP Payload for Opus"):

| Parameter | What it controls | Voice-agent recommendation |
|---|---|---|
| `stereo` / `sprop-stereo` | Receiver / sender wants stereo decoding/encoding | `0` — voice is mono |
| `useinbandfec` | Opus inband forward-error correction | `1` — recovers one lost packet without retx |
| `usedtx` | Discontinuous transmission — stop sending RTP during silence | `0` *for a voice agent*. DTX looks great on bandwidth graphs and destroys downstream VAD / endpointing (exercise mod-106 ex-01). Make this choice explicitly. |
| `maxplaybackrate` | Receiver-side max decode rate | Leave unset or `48000`. |
| `maxaveragebitrate` | Ceiling on the encoder's rate | `24000`–`32000` for mono voice. Below `16000` noticeably degrades consonant clarity. |
| `cbr` | Constant bitrate | `0` (VBR). CBR is a legacy SIP/PSTN concern. |
| `minptime` / `ptime` | Minimum / default packetization (ms per RTP packet) | `20` is the WebRTC default; `10` reduces latency at the cost of per-packet overhead. |

Set them explicitly. Browsers pick sane defaults, but *which* defaults differ by browser+version, and you want your voice agent to sound the same for every caller. (RFC 7587: `https://datatracker.ietf.org/doc/html/rfc7587`)

### 2.6 Minimal signaling-server shape (for context)

The exercise is about the client, but your validation needs *something* to answer the offer. For local testing, a trivial echo server (aiortc, Pion, or `livekit-server` in dev mode) is enough. The echo-server contract:

1. Accept the client's SDP offer.
2. Create an answer that advertises Opus audio sendrecv, applies the `fmtp` the client requested, and reflects the audio track back.
3. Return the answer.

Anything more (bot, LLM response, STT) is downstream module territory. Pin that scope so the exercise doesn't balloon.

## 3. Validation steps

1. **Load the page, click Start, speak.** You should hear yourself (echo path) with ~200 ms round-trip latency on localhost. On a real network over TURN, 200–400 ms is normal.
2. **Verify the codec.** In Chromium, open `chrome://webrtc-internals`. Find your `RTCPeerConnection`, drill into `outbound-rtp` audio stats, confirm `codecId` resolves (via the `codec` report) to `mimeType: audio/opus`. In Firefox use `about:webrtc`. (`https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Statistics`)
3. **Verify the fmtp.** Dump `pc.localDescription.sdp` to console and confirm the Opus `a=fmtp` line includes `useinbandfec=1;usedtx=0;maxaveragebitrate=32000;stereo=0`. The ordering within the fmtp line does not matter.
4. **Verify there is no G.711 fallback.** After setCodecPreferences you should see exactly one `a=rtpmap: … opus/48000/2` and *no* `a=rtpmap: … PCMU/8000` or `PCMA/8000` lines in `m=audio`. If you intentionally kept `telephone-event`, confirm that only.
5. **Verify ICE restart.** Toggle Wi-Fi off/on. `iceConnectionState` should walk `connected → disconnected → failed → (restartIce) → checking → connected`.
6. **Verify Safari / mobile.** Open the same page on an iPhone. Autoplay should still work after the first button press. If you see `NotAllowedError`, you fired `getUserMedia` before a user gesture; move it into the click handler.
7. **Verify permission revocation.** In the browser site settings, revoke microphone. On the next `Start`, `getUserMedia` should reject with `NotAllowedError`, not hang. Surface the error to the user; voice agents that silently "connect" with a muted mic are a top-N support ticket.
8. **Verify TURN path.** Force relay by setting `iceTransportPolicy: 'relay'` on the `RTCPeerConnection` config, provide a real TURN credential, confirm the call still establishes. Without this, you've only tested happy-path NATs.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| `getUserMedia` constraints are explicit | 10 % | `channelCount`, `sampleRate`, `echoCancellation`, `noiseSuppression`, `autoGainControl` all set | `deviceId` plumbed through so the user can pick a mic |
| PeerConnection config is production-shaped | 10 % | `bundlePolicy: 'max-bundle'`, `rtcpMuxPolicy: 'require'`, ICE servers include STUN and TURN | `iceTransportPolicy: 'relay'` toggled for TURN-only test |
| Opus is pinned via API | 20 % | `setCodecPreferences` orders Opus first; G.711 dropped unless justified | Fallback handling if `setCodecPreferences` is not available in the target browser |
| Opus fmtp is tuned for voice | 15 % | `stereo=0`, `useinbandfec=1`, `usedtx=0`, `maxaveragebitrate` set in-range | `minptime`/`ptime` and `maxplaybackrate` also set with rationale |
| Signaling + remote track wiring | 10 % | Remote track attaches to `<audio>`, `autoplay+playsinline` set | Perfect-negotiation pattern (impolite/polite) implemented |
| ICE / resilience | 10 % | `iceConnectionState` logged; `restartIce()` on `failed` | Reconnection UI; backoff; TURN credential refresh |
| Validation evidence | 15 % | `webrtc-internals` screenshot showing Opus codecId; getStats loop running | P50/P95 jitter + packet-loss numbers from a real network |
| Error surfaces | 10 % | `NotAllowedError`, `NotFoundError`, `OverconstrainedError` each handled | `permissions.query` used to gate the mic-permission prompt |

Below 70 % is a fail-and-redo. The most common sub-70 failure is "it works" without evidence that Opus actually negotiated — the browser quietly fell back to G.711 after an API misuse and the engineer didn't look at webrtc-internals.

## 5. Common mistakes

- **Calling `getUserMedia` on page load.** iOS Safari rejects any `getUserMedia` that isn't within a user gesture. Move it into a click handler.
- **Omitting `playsinline`.** On iOS the audio element full-screens and the call aborts. Always set `autoplay playsinline`.
- **Trusting defaults, not inspecting SDP.** The browser default *is* Opus today. It won't be tomorrow (Chromium is shipping `opus` + `L16` + `red` variants). The whole point of the exercise is to be explicit so that your calls sound the same next quarter.
- **Setting `usedtx=1` to "save bandwidth."** DTX breaks the downstream VAD because the backend sees literal silence instead of a continuous packet flow with low-energy audio. Only enable DTX if you own the VAD and it is explicitly DTX-aware.
- **Leaving `stereo=1`.** Doubles the bitrate, buys nothing for mono voice, and some SFUs will refuse mixed stereo/mono rooms.
- **No TURN server.** STUN alone covers symmetric-cone NAT. It does not cover symmetric NAT, corporate egress blocking UDP, or any enterprise firewall worth the name. Without TURN your connection rate on enterprise networks falls off a cliff.
- **Confusing `setCodecPreferences` ordering with "removal."** `setCodecPreferences` reorders — it does not delete. If you want to *remove* G.711, pass only the codecs you want to keep; anything you omit is dropped.
- **Mangling SDP after `setLocalDescription`.** The SDP is immutable once set. Mutate the offer **before** `setLocalDescription`; the browser will re-serialize your string into whatever form it actually represents. If the mutated line disappears, that means the browser didn't accept it (usually a syntax error in the fmtp).
- **No `restartIce()` on `failed`.** The call appears to "hang up after 30 s" every time Wi-Fi hiccups. Users read this as "the agent crashed."
- **Starting the stats loop before `setRemoteDescription`.** Reports will be sparse until the connection is up; this is fine, but logging "no reports" scares reviewers. Guard the loop on `iceConnectionState === 'connected'`.

## 6. References

Primary standards:

- RFC 8866 — SDP: Session Description Protocol — `https://datatracker.ietf.org/doc/html/rfc8866`
- RFC 6716 — Definition of the Opus Audio Codec — `https://datatracker.ietf.org/doc/html/rfc6716`
- RFC 7587 — RTP Payload Format for the Opus Speech and Audio Codec — `https://datatracker.ietf.org/doc/html/rfc7587`
- RFC 7874 — WebRTC Audio Codec and Processing Requirements — `https://datatracker.ietf.org/doc/html/rfc7874`
- RFC 8445 — Interactive Connectivity Establishment (ICE) — `https://datatracker.ietf.org/doc/html/rfc8445`
- RFC 5389 / 8489 — STUN — `https://datatracker.ietf.org/doc/html/rfc8489`
- RFC 5766 / 8656 — TURN — `https://datatracker.ietf.org/doc/html/rfc8656`
- RFC 3550 — RTP: A Transport Protocol for Real-Time Applications — `https://datatracker.ietf.org/doc/html/rfc3550`
- W3C `webrtc` — WebRTC: Real-Time Communication Between Browsers — `https://www.w3.org/TR/webrtc/`
- W3C `mediacapture-main` — Media Capture and Streams — `https://www.w3.org/TR/mediacapture-main/`
- W3C `webrtc-stats` — Identifiers for WebRTC's Statistics API — `https://www.w3.org/TR/webrtc-stats/`

Browser documentation:

- MDN — WebRTC API — `https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API`
- MDN — Perfect negotiation pattern — `https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Perfect_negotiation_pattern`
- MDN — `getUserMedia` — `https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia`
- MDN — `setCodecPreferences` — `https://developer.mozilla.org/en-US/docs/Web/API/RTCRtpTransceiver/setCodecPreferences`
- Chrome `webrtc-internals` guide — `https://webrtc.org/getting-started/testing`
- `about:webrtc` (Firefox) — built-in URL in the browser

Standards / policy anchors (used indirectly by the compliance posture around media capture):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source policy note. API surface and codec defaults change release-to-release in every browser; all parameter names, event names, and default values carry `<!-- verify-at-runtime: ... -->` markers because they are the kind of detail that moves. Re-verify against the W3C spec and MDN before quoting externally.
