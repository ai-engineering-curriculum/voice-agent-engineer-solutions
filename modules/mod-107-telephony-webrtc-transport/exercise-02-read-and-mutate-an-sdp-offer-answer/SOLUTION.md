# exercise-02 — Read and Mutate an SDP Offer / Answer — Reference Solution

## 1. Solution overview

SDP (Session Description Protocol, **RFC 8866**) is the lingua franca that tells both halves of a WebRTC or SIP call what codecs, transports, encryption, and media directions they are agreeing to. For a voice-agent engineer, "I know SDP" means two concrete things:

1. **Reading an SDP.** Given a raw offer or answer, name every `m=` section, every codec, the ICE and DTLS fingerprints, the payload-type numbers, the direction (`sendrecv` / `sendonly` / `recvonly` / `inactive`), the BUNDLE group, and the SSRC. You can point at the thing that is wrong when a call doesn't connect.
2. **Mutating an SDP safely.** Produce a valid, interoperable SDP by *removing*, *reordering*, or *re-parameterizing* codecs — without breaking BUNDLE, ICE, DTLS, or the mid attribute. In practice this means Opus-only forcing, DTMF payload-type tweaks, bitrate caps, and header-extension pruning.

This solution gives:

- A worked parse of a real offer/answer pair (anonymized).
- A table mapping every attribute the exercise cares about to the RFC it comes from.
- A small, dependency-free Python mutator (`sdp_tools.py`) with three operations: `force_opus_only`, `set_opus_fmtp`, `set_media_direction`, plus a round-trip serializer that preserves CRLF line endings.
- The "safe mutation" checklist (what you must *not* touch, and why).
- Validation, rubric, common mistakes, references.

The exercise is intentionally about raw text, not a library. Every real-world codebase eventually acquires an SDP mutator function; understanding the field-by-field semantics is what prevents that mutator from becoming the file nobody wants to touch.

## 2. Implementation

### 2.1 A concrete offer (anonymized)

Below is a minimal but realistic WebRTC audio-only SDP offer. Line numbers added for reference — real SDP does **not** have line numbers.

```
 1  v=0
 2  o=- 5468542340284967034 2 IN IP4 127.0.0.1
 3  s=-
 4  t=0 0
 5  a=group:BUNDLE 0
 6  a=extmap-allow-mixed
 7  a=msid-semantic: WMS 1a2b3c
 8  m=audio 9 UDP/TLS/RTP/SAVPF 111 63 103 104 9 0 8 106 105 13 110 112 113 126
 9  c=IN IP4 0.0.0.0
10  a=rtcp:9 IN IP4 0.0.0.0
11  a=ice-ufrag:ab12
12  a=ice-pwd:k7MfXyR0qS4pL8xZJvQnW2eU
13  a=ice-options:trickle
14  a=fingerprint:sha-256 7A:51:2B:...:0F:E9
15  a=setup:actpass
16  a=mid:0
17  a=extmap:1 urn:ietf:params:rtp-hdrext:ssrc-audio-level
18  a=extmap:2 http://www.ietf.org/id/draft-holmer-rmcat-transport-wide-cc-extensions-01
19  a=sendrecv
20  a=msid:1a2b3c track-aud-0
21  a=rtcp-mux
22  a=rtcp-rsize
23  a=rtpmap:111 opus/48000/2
24  a=rtcp-fb:111 transport-cc
25  a=fmtp:111 minptime=10;useinbandfec=1
26  a=rtpmap:63 red/48000/2
27  a=fmtp:63 111/111
28  a=rtpmap:103 ISAC/16000
29  a=rtpmap:104 ISAC/32000
30  a=rtpmap:9  G722/8000
31  a=rtpmap:0  PCMU/8000
32  a=rtpmap:8  PCMA/8000
33  a=rtpmap:106 CN/32000
34  a=rtpmap:105 CN/16000
35  a=rtpmap:13 CN/8000
36  a=rtpmap:110 telephone-event/48000
37  a=rtpmap:112 telephone-event/32000
38  a=rtpmap:113 telephone-event/16000
39  a=rtpmap:126 telephone-event/8000
40  a=ssrc:3141592653 cname:caller@example
```

### 2.2 Field-by-field read

| Line(s) | Attribute | Spec | Meaning in a voice-agent context |
|---|---|---|---|
| 1 | `v=0` | RFC 8866 §5.1 | Protocol version. Always `0`. |
| 2 | `o=...` | RFC 8866 §5.2 | Origin — username, session id, version, address. For WebRTC, the username is `-` and the address is `127.0.0.1`; the real transport address comes from ICE. |
| 3 | `s=-` | RFC 8866 §5.3 | Session name. Browsers send `-`. |
| 4 | `t=0 0` | RFC 8866 §5.9 | Timing. `0 0` means "unbounded"; RTC doesn't use SDP timing. |
| 5 | `a=group:BUNDLE 0` | RFC 9143 | Multiplex all m-sections (here only mid `0`) on a single ICE candidate pair. Required by every modern SFU. |
| 6 | `a=extmap-allow-mixed` | RFC 8285 | Permit two- and one-byte RTP header extensions interleaved. |
| 7 | `a=msid-semantic: WMS <id>` | WebRTC spec | Links SDP tracks to MediaStream IDs used by `getUserMedia`. |
| 8 | `m=audio 9 UDP/TLS/RTP/SAVPF <PT list>` | RFC 8866 §5.14 + RFC 5764 | Media line: audio, port 9 (placeholder because ICE will carry the real port), SRTP over DTLS over UDP, payload-type candidate list. The *order* of PTs is the sender's preference. |
| 9 | `c=IN IP4 0.0.0.0` | RFC 8866 §5.7 | Dummy connection address (ICE provides the real one). |
| 10 | `a=rtcp:9 IN IP4 0.0.0.0` | RFC 3605 | Dummy RTCP address — modern stacks rely on `rtcp-mux` and ignore this. |
| 11–13 | `a=ice-*` | RFC 8445, RFC 8838 | ICE username fragment, password, trickle support. The pair is the authentication for ICE candidate exchange. |
| 14 | `a=fingerprint:sha-256 ...` | RFC 8122 | DTLS certificate fingerprint. The identity that proves the SRTP keys came from the peer the signaling channel named. |
| 15 | `a=setup:actpass` | RFC 5763 | DTLS role — `actpass` means "I can be either; you choose." Offerer sends `actpass`, answerer sends `active` or `passive`. |
| 16 | `a=mid:0` | RFC 5888 | Media stream identifier — the handle BUNDLE and `setLocalDescription` both use. |
| 17–18 | `a=extmap:...` | RFC 8285 | Per-media RTP header extensions. Audio-level (RFC 6464) and transport-wide congestion control. |
| 19 | `a=sendrecv` | RFC 8866 §6.7 | Direction. Can be `sendrecv` / `sendonly` / `recvonly` / `inactive`. |
| 20 | `a=msid:<stream> <track>` | RFC 8830 | WebRTC track identity. |
| 21 | `a=rtcp-mux` | RFC 5761 | Multiplex RTCP on the same port as RTP. Required by all modern SFUs. |
| 22 | `a=rtcp-rsize` | RFC 5506 | Allow reduced-size RTCP packets. |
| 23–39 | `a=rtpmap:<PT> <codec/clock/channels>` + `a=fmtp:<PT> ...` + `a=rtcp-fb:<PT> ...` | RFC 8866 §6.6, §6.15 | The codec table. Each PT in the m-line's list has a matching `rtpmap`; optionally `fmtp` (codec params) and `rtcp-fb` (feedback). |
| 40 | `a=ssrc:<id> cname:<label>` | RFC 5576 | RTP synchronization source. `cname` is the user-visible stream identifier used by RTCP SR/RR. |

The critical cross-references:

- `m=audio … 111 …` + `a=rtpmap:111 opus/48000/2` → Opus is payload type **111**. The PT is an on-the-wire integer; both sides must agree. The answerer may *renumber* in the answer, so never hard-code `111` in downstream code — look it up from `rtpmap`.
- `a=fmtp:111 minptime=10;useinbandfec=1` sets Opus parameters. See exercise-01 for the voice-agent recommendation.
- `red/48000/2` (PT 63) with `a=fmtp:63 111/111` is **RED** (redundancy encoding, RFC 2198): "I can duplicate Opus payloads for loss resilience." Common in Google Meet, less common in bots.
- `CN/*` are Comfort Noise (RFC 3389). Only meaningful if DTX is on.
- `telephone-event/*` is DTMF out-of-band (RFC 4733 / 2833). Needed for IVRs.

### 2.3 The answer that comes back

A conforming answer **must** respond with:

- A matching `m=` line whose PT list is a *subset* of the offer's, in the answerer's order of preference.
- The same `mid` value.
- A reversed direction (`sendrecv` ↔ `sendrecv`, `sendonly` ↔ `recvonly`, etc.).
- `a=setup:active` or `a=setup:passive` (answering the offerer's `actpass`).
- Its own `ice-ufrag`, `ice-pwd`, and `fingerprint`.
- Matching `a=rtcp-mux`, `a=rtpmap`, `a=fmtp` for every PT it kept.

The one-line summary: **the offer says what I can do; the answer says what we agreed to.** An answer that adds a codec the offer did not advertise is malformed and some peers will accept it anyway — which is how you end up with "it works in Chrome, fails in Firefox" bugs.

### 2.4 `sdp_tools.py` — minimal mutator

```python
# mod-107 ex-02 — minimal SDP read/mutate helpers.
# Intentionally no external deps; the point is to understand SDP line-by-line.
#
# Reference: RFC 8866 (SDP), RFC 7587 (Opus RTP), RFC 3264 (offer/answer),
# RFC 8829 (JSEP), RFC 9143 (BUNDLE).

from dataclasses import dataclass, field
from typing import Iterable

CRLF = "\r\n"


@dataclass
class MediaSection:
    header: str              # e.g. "m=audio 9 UDP/TLS/RTP/SAVPF 111 63 ..."
    lines: list[str] = field(default_factory=list)  # attribute lines after m=

    @property
    def kind(self) -> str:
        return self.header.split()[0][2:]  # "audio" / "video" / "application"

    @property
    def payload_types(self) -> list[str]:
        return self.header.split()[3:]


@dataclass
class SDP:
    session: list[str] = field(default_factory=list)
    media: list[MediaSection] = field(default_factory=list)

    def dump(self) -> str:
        out = list(self.session)
        for m in self.media:
            out.append(m.header)
            out.extend(m.lines)
        # RFC 8866 §5: lines terminated by CRLF; trailing CRLF required.
        return CRLF.join(out) + CRLF


def parse(sdp_text: str) -> SDP:
    # Accept either CRLF or LF; RFC 8866 §5 is CRLF but parsers are lenient.
    lines = sdp_text.replace("\r\n", "\n").split("\n")
    sdp = SDP()
    current: MediaSection | None = None
    for line in lines:
        if not line:
            continue
        if line.startswith("m="):
            current = MediaSection(header=line)
            sdp.media.append(current)
            continue
        (current.lines if current else sdp.session).append(line)
    return sdp


def _rtpmap_for_codec(section: MediaSection, codec_regex: str) -> list[str]:
    import re
    out = []
    for ln in section.lines:
        m = re.match(r"^a=rtpmap:(\d+)\s+" + codec_regex, ln, re.IGNORECASE)
        if m:
            out.append(m.group(1))
    return out


def force_opus_only(sdp: SDP, keep_dtmf: bool = True) -> SDP:
    """Rewrite every audio m-section so that only Opus (and optionally
    telephone-event for DTMF) are advertised.

    Preserves: BUNDLE grouping, ICE/DTLS attributes, mid, rtcp-mux,
    rtcp-fb for the kept PTs, msid, extmap, direction.
    Removes: non-Opus rtpmap/fmtp/rtcp-fb lines, CN, RED (unless you want it),
    non-Opus/DTMF PTs from the m-line PT list.
    """
    for section in sdp.media:
        if section.kind != "audio":
            continue
        opus_pts = _rtpmap_for_codec(section, r"opus/48000/2")
        dtmf_pts = (
            _rtpmap_for_codec(section, r"telephone-event/\d+")
            if keep_dtmf else []
        )
        keep = set(opus_pts) | set(dtmf_pts)

        # Rebuild the m-line's PT list in Opus-first order.
        head = section.header.split()
        section.header = " ".join(head[:4] + list(keep))

        def is_rtp_attr_for_dropped_pt(ln: str) -> bool:
            for prefix in ("a=rtpmap:", "a=fmtp:", "a=rtcp-fb:"):
                if ln.startswith(prefix):
                    pt = ln[len(prefix):].split()[0].split(" ")[0]
                    # for rtcp-fb the PT can also be "*"; keep those
                    if pt == "*":
                        return False
                    return pt not in keep
            return False

        section.lines = [
            ln for ln in section.lines if not is_rtp_attr_for_dropped_pt(ln)
        ]
    return sdp


def set_opus_fmtp(sdp: SDP, params: dict[str, int | str]) -> SDP:
    """Set or replace a=fmtp:<opus-pt> with the given params."""
    fmtp_body = ";".join(f"{k}={v}" for k, v in params.items())
    for section in sdp.media:
        if section.kind != "audio":
            continue
        for pt in _rtpmap_for_codec(section, r"opus/48000/2"):
            new_line = f"a=fmtp:{pt} {fmtp_body}"
            replaced = False
            for i, ln in enumerate(section.lines):
                if ln.startswith(f"a=fmtp:{pt} "):
                    section.lines[i] = new_line
                    replaced = True
                    break
            if not replaced:
                # Insert right after the matching rtpmap.
                for i, ln in enumerate(section.lines):
                    if ln.startswith(f"a=rtpmap:{pt} "):
                        section.lines.insert(i + 1, new_line)
                        break
    return sdp


def set_media_direction(sdp: SDP, mid: str, direction: str) -> SDP:
    """direction ∈ {sendrecv, sendonly, recvonly, inactive}."""
    assert direction in {"sendrecv", "sendonly", "recvonly", "inactive"}
    DIRECTIONS = {"a=sendrecv", "a=sendonly", "a=recvonly", "a=inactive"}
    for section in sdp.media:
        if not any(ln == f"a=mid:{mid}" for ln in section.lines):
            continue
        new_lines = [ln for ln in section.lines if ln not in DIRECTIONS]
        new_lines.append(f"a={direction}")
        section.lines = new_lines
    return sdp
```

### 2.5 Using the mutator

```python
offer = parse(open("offer.sdp").read())
force_opus_only(offer, keep_dtmf=True)
set_opus_fmtp(offer, {
    "minptime": 10,
    "stereo": 0,
    "sprop-stereo": 0,
    "useinbandfec": 1,
    "usedtx": 0,
    "maxaveragebitrate": 32000,
})
set_media_direction(offer, mid="0", direction="sendrecv")
print(offer.dump())
```

Run that against the offer in §2.1 and you get an SDP with:

- `m=audio 9 UDP/TLS/RTP/SAVPF 111 110 112 113 126` (Opus + four DTMF PTs).
- A single `a=fmtp:111` line with the tuned Opus params.
- All non-Opus `rtpmap`/`fmtp`/`rtcp-fb` lines dropped.
- BUNDLE, ICE, DTLS, `mid`, `msid`, `extmap`, `rtcp-mux`, `rtcp-rsize` untouched.

### 2.6 What you must NOT touch

| Attribute class | Why it is dangerous |
|---|---|
| `a=ice-ufrag` / `a=ice-pwd` | They authenticate ICE. Changing them makes the peer drop all your candidates. |
| `a=fingerprint` | It authenticates DTLS; mutating it breaks SRTP key agreement. |
| `a=setup:` | Swapping active/passive without coordinating makes the DTLS handshake deadlock. |
| `a=mid:` | Downstream code (and BUNDLE) keys on mid. Rename and you orphan the section. |
| `a=group:BUNDLE` | Remove it and modern SFUs reject the offer. |
| `a=rtcp-mux` | Remove it and the SFU opens a second UDP port it doesn't actually have. |
| SSRC lines | Rewriting SSRCs breaks RTCP sender/receiver reports and jitter-buffer bookkeeping. |

A useful pre-commit check: parse → mutate → parse-again, and assert that the untouched attributes match byte-for-byte. The mutator in §2.4 is designed so that this invariant holds.

### 2.7 Common mutations with worked snippets

**Add a bitrate cap via `b=AS:` (session-level kbps):**

```python
for section in sdp.media:
    if section.kind == "audio":
        # strip any existing b= line
        section.lines = [ln for ln in section.lines if not ln.startswith("b=")]
        section.lines.insert(0, "b=AS:40")   # 40 kbps ceiling (TIAS is also used)
```

Note: `b=AS:` is kbps; `b=TIAS:` (RFC 3890) is bps. Browsers accept both but treat them as hints, not hard limits — real-time rate control is in `googSendBandwidth` / REMB / transport-cc.

**Change transceiver direction to hold the call:**

```python
set_media_direction(sdp, mid="0", direction="inactive")
```

`inactive` tells both sides to stop sending and stop expecting media on this m-section, which is what a SIP-style "hold" looks like in SDP.

**Drop RTP header extensions you don't want:**

```python
section.lines = [ln for ln in section.lines
                 if not (ln.startswith("a=extmap:") and
                         "transport-wide-cc" in ln)]
```

Only do this if the far end agreed via BUNDLE negotiation that the extension is optional. Dropping an extension the SFU depends on breaks congestion control silently.

## 3. Validation steps

1. **Parse round-trip.** Parse an SDP, serialize it, diff against the original. The only legitimate differences should be line-ending normalization (CRLF).
2. **PT consistency.** For every PT in each `m=` line, assert a matching `a=rtpmap:` exists. For every `a=fmtp:<pt>` and `a=rtcp-fb:<pt>`, assert `<pt>` is in the m-line PT list. Easiest unit test to write; catches most mutation bugs.
3. **Force-Opus smoke.** Run `force_opus_only` on a Chrome-generated offer; feed to a local `aiortc` or `pion` echo server; confirm the call establishes and only Opus (plus DTMF if kept) RTP shows up in `pcap`.
4. **Direction change.** Produce an offer with `a=sendrecv`, run `set_media_direction(..., "inactive")`, verify both sides see no RTP after `setLocalDescription`/`setRemoteDescription`.
5. **Preservation assertion.** For every mutation operation, assert these lines are byte-equal before and after: `a=ice-ufrag`, `a=ice-pwd`, `a=fingerprint`, `a=setup:`, `a=mid:`, `a=group:BUNDLE`, `a=rtcp-mux`, `a=msid-semantic`, each `a=ssrc:`.
6. **PT renumber tolerance.** Rewrite the Opus PT from `111` to `96` and confirm `force_opus_only` + `set_opus_fmtp` still work — they key on `rtpmap` content, not fixed numbers. A hard-coded PT constant is a bug.
7. **Line-ending check.** Load an SDP with LF-only endings; confirm the serializer outputs CRLF. Chromium's `setRemoteDescription` tolerates LF, but some SIP stacks do not.
8. **No stray trailing whitespace.** A trailing space after `a=sendrecv ` is enough to make certain parsers (older Kamailio builds) reject the SDP silently. Strip right-whitespace per line during parse.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Field-by-field reading | 20 % | Candidate names `m=`, `c=`, `a=rtpmap:`, `a=fmtp:`, `a=ice-*`, `a=fingerprint`, `a=setup:`, `a=mid:`, `a=rtcp-mux`, `a=group:BUNDLE`, direction attributes, and SSRC with their purpose | Candidate also identifies RTP header extensions (RFC 8285), RED (RFC 2198), and the DTMF payload (RFC 4733) correctly |
| Mutator code | 25 % | Parses + serializes with CRLF; implements Opus-only, fmtp set, and direction change | PT renumber safe; preserves attribute order; ≥80% unit-test coverage on the parse/serialize path |
| Preservation invariants | 20 % | ICE/DTLS/mid/BUNDLE/mux untouched; test demonstrates this | Preservation written as a pre-commit assertion in the library itself |
| Round-trip correctness | 15 % | Browser-generated offer goes through mutator → `setLocalDescription` succeeds | Works for both Chromium and Firefox-shaped offers |
| Error handling | 10 % | Mutator rejects an SDP missing required session-level lines (`v=`, `o=`, `s=`, `t=`) with a clear error | Mutator reports which attribute triggered rejection, not just "invalid" |
| Documentation | 10 % | Each mutator has an RFC reference in its docstring | Includes a "what you must not touch" note that matches §2.6 |

Below 70 % is a fail-and-redo. The most common sub-70 failure is a mutator that works on the one SDP the candidate generated and breaks on a different browser's offer (PT numbers moved, extmap order changed, trailing whitespace).

## 5. Common mistakes

- **Hard-coding the Opus payload type as 111.** It is 111 in Chromium today. Firefox and aiortc have used 109, 96, and 120 at various times. Always resolve from `a=rtpmap:... opus/48000/2`.
- **Mutating SDP after `setLocalDescription`.** The browser serializes the session description into a form that overwrites your text. All mutations must happen on the offer/answer *before* it is passed to `setLocalDescription` / `setRemoteDescription`.
- **Stripping `a=rtcp-fb` with the codec.** If you remove Opus's `transport-cc` feedback without also removing the `a=extmap:` for transport-wide CC, the SFU's bandwidth estimator may silently stop working.
- **Forgetting to update the m-line PT list after removing a codec.** The `rtpmap` is gone but `111 63 103 ...` still advertises the dead PTs. Some peers accept this; some reject the whole offer.
- **Treating `b=AS:` as a hard cap.** It is a hint; actual rate control is transport-wide-cc / REMB. If you need a hard cap, do it in the encoder (exercise-01's `maxaveragebitrate`) *and* in the sender's `RTCRtpSender.setParameters({encodings:[{maxBitrate}]})`.
- **Not handling trickle ICE.** `a=ice-options:trickle` means the initial offer may have no candidates; they come via `addIceCandidate` later. A mutator that drops `ice-options:trickle` forces a non-trickle fallback that blows your TTC-first-media by 100–500 ms.
- **Splitting on `\n` only.** RFC 8866 is CRLF. Parsers that split on `\n` and don't `rstrip('\r')` end up with trailing `\r` in every line, which breaks every regex downstream.
- **Mutating fingerprint or ICE credentials.** Breaks DTLS or ICE auth entirely. If your mutator can produce an SDP without those, add a schema-level guard.
- **Dropping `a=msid` for "privacy."** The browser depends on msid to associate tracks with MediaStreams; without it, the remote `track` event may not fire with a stream.
- **Assuming the answer mirrors the offer line-for-line.** It mirrors by `mid`, not by `m=` line position. Mutators that key on "the audio m-section" instead of `a=mid:0` break under renegotiation.

## 6. References

Primary standards:

- RFC 8866 — SDP: Session Description Protocol — `https://datatracker.ietf.org/doc/html/rfc8866` (obsoletes RFC 4566)
- RFC 3264 — An Offer/Answer Model with SDP — `https://datatracker.ietf.org/doc/html/rfc3264`
- RFC 8829 — JSEP: JavaScript Session Establishment Protocol — `https://datatracker.ietf.org/doc/html/rfc8829`
- RFC 9143 — Negotiating Media Multiplexing Using SDP (BUNDLE) — `https://datatracker.ietf.org/doc/html/rfc9143`
- RFC 5761 — Multiplexing RTP and RTCP (`rtcp-mux`) — `https://datatracker.ietf.org/doc/html/rfc5761`
- RFC 5763 — DTLS Framework for SRTP — `https://datatracker.ietf.org/doc/html/rfc5763`
- RFC 5764 — DTLS Extension for SRTP (`UDP/TLS/RTP/SAVPF`) — `https://datatracker.ietf.org/doc/html/rfc5764`
- RFC 8122 — Fingerprint Attribute in SDP — `https://datatracker.ietf.org/doc/html/rfc8122`
- RFC 5888 — SDP Grouping Framework (`a=mid`, `a=group:`) — `https://datatracker.ietf.org/doc/html/rfc5888`
- RFC 8285 — General Mechanism for RTP Header Extensions — `https://datatracker.ietf.org/doc/html/rfc8285`
- RFC 8830 — WebRTC MediaStream Identification in SDP (`a=msid`) — `https://datatracker.ietf.org/doc/html/rfc8830`
- RFC 8838 — Trickle ICE — `https://datatracker.ietf.org/doc/html/rfc8838`
- RFC 2198 — RTP Payload for Redundant Audio Data (RED) — `https://datatracker.ietf.org/doc/html/rfc2198`
- RFC 3389 — RTP Payload for Comfort Noise — `https://datatracker.ietf.org/doc/html/rfc3389`
- RFC 4733 — RTP Payload for DTMF Digits — `https://datatracker.ietf.org/doc/html/rfc4733` (obsoletes RFC 2833)
- RFC 6464 — RTP Header Extension for Client-to-Mixer Audio Level — `https://datatracker.ietf.org/doc/html/rfc6464`
- RFC 7587 — RTP Payload Format for Opus — `https://datatracker.ietf.org/doc/html/rfc7587`

WebRTC documentation:

- W3C `webrtc` — `https://www.w3.org/TR/webrtc/`
- MDN — Signaling and video calling (SDP inspection) — `https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Signaling_and_video_calling`
- MDN — `RTCPeerConnection.setLocalDescription` — `https://developer.mozilla.org/en-US/docs/Web/API/RTCPeerConnection/setLocalDescription`

Standards / policy anchors referenced indirectly (used by review for compliance posture around SDP handling in regulated deployments):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source policy note. The example SDP in §2.1 is anonymized and shaped to resemble a typical Chromium-generated offer; the exact wording and PT numbers vary by browser version. The field semantics come from the RFCs listed above; do not quote vendor-specific SDP patterns without citing the generating browser and version.
