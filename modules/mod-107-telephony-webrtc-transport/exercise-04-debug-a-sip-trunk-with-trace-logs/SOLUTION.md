# exercise-04 — Debug a SIP Trunk with Trace Logs — Reference Solution

## 1. Solution overview

A SIP trunk is the glue between your voice-agent stack (typically WebRTC/LiveKit/Twilio) and the PSTN. When it breaks, the symptom is always "the phone rings and then …nothing," and the only ground truth is the **SIP trace**: a packet-level view of INVITE / 1xx / 2xx / 3xx / 4xx / 5xx / 6xx responses, SDP offer/answer bodies, and RTP (or lack thereof). An engineer who can read a SIP trace can locate where the call died without guessing.

This solution covers:

- A compact reference for the SIP call-flow states you must recognize.
- A worked trace of a successful call — line by line — so the "normal" shape is unambiguous.
- Three worked failure traces mapped to their root causes: codec mismatch, early-media black-hole, and auth/digest.
- Tooling: `sngrep`, `pjsua`, `Wireshark`, Asterisk `sip set debug on`, Kamailio `sipdump`, Twilio call debugger, LiveKit SIP logs.
- Rubric, common mistakes, references.

The exercise is to **debug**, not to re-implement SIP. Spend your reading budget on the response codes and SDP bodies.

<!-- verify-at-runtime: carrier behaviors (especially which "noise" headers get added) vary. The RFCs are stable but trace-tool UIs and vendor dashboards do not. Re-verify against current docs when you run the exercise. -->

## 2. Implementation

### 2.1 The SIP state machine — minimum you must recognize

SIP (RFC 3261) is request/response over UDP/TCP/TLS. For a voice-agent trunk, the only method set you need fluent recognition of is:

| Method | Purpose |
|---|---|
| `INVITE` | Start or renegotiate a session. Carries SDP in the body. |
| `ACK` | Final hop of the three-way handshake for `INVITE`. |
| `BYE` | End the session. |
| `CANCEL` | Abort a pending INVITE (before the final response). |
| `REGISTER` | Tell a registrar where a user-agent is reachable. Rarely needed for trunks. |
| `OPTIONS` | Keep-alive / capability probe. SBCs use it to detect dead peers. |
| `REFER` | Transfer. See exercise-06. |
| `INFO` | Mid-dialog signaling (DTMF, call controls). See exercise-06. |
| `UPDATE` | Renegotiate without a full re-INVITE. |
| `PRACK` | Reliable provisional responses (RFC 3262). |

Response-code classes (RFC 3261 §21):

| Class | Meaning | What you expect to see |
|---|---|---|
| 1xx | Provisional | `100 Trying`, `180 Ringing`, `183 Session Progress` (early media) |
| 2xx | Success | `200 OK` — call is answered; dialog is up |
| 3xx | Redirection | `302 Moved Temporarily` — redirect to another URI |
| 4xx | Client error | `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `407 Proxy Auth Required`, `408 Request Timeout`, `480 Temporarily Unavailable`, `486 Busy Here`, `488 Not Acceptable Here` (codec/SDP mismatch) |
| 5xx | Server error | `500 Server Internal Error`, `503 Service Unavailable` |
| 6xx | Global failure | `600 Busy Everywhere`, `603 Decline` |

The "critical five" for SIP-trunk debugging: **401/407** (auth), **480** (routing), **486** (busy), **488** (SDP/codec mismatch), **503** (upstream carrier dead).

### 2.2 The happy path — read this first

A successful inbound call from PSTN → your agent via a SIP trunk:

```
1)  carrier → us:    INVITE sip:+15551234567@sip.example.com SIP/2.0
                     SDP offer: m=audio 24000 RTP/AVP 0 8 101  (PCMU, PCMA, RFC2833)
2)  us → carrier:    SIP/2.0 100 Trying
3)  us → carrier:    SIP/2.0 180 Ringing
4)  us → carrier:    SIP/2.0 200 OK
                     SDP answer: m=audio 40000 RTP/AVP 0 101 (we accept PCMU + RFC2833)
5)  carrier → us:    ACK sip:… SIP/2.0
    << RTP flows in both directions >>
6)  us → carrier:    BYE sip:… SIP/2.0
7)  carrier → us:    SIP/2.0 200 OK
```

Properties to notice:

- `100 Trying` is suppressed by some stacks (it is optional as a hop-by-hop hint).
- `180 Ringing` may be accompanied by `183 Session Progress` that carries an SDP early-media offer so the carrier can play ringback. Modern carriers often skip 180 and go straight to 183.
- The `ACK` is end-to-end for `2xx` responses. It is *not* carried in a transaction state machine — if you don't see an ACK after your 200 OK, the call is half-open and the carrier will BYE you after T1*64 ≈ 32 s.
- The SDP in the 200 OK is the **answer**; it must be a subset of the INVITE's offer (RFC 3264). Adding a new codec in the answer is malformed.

### 2.3 Failure trace #1 — `488 Not Acceptable Here` (codec mismatch)

```
INVITE sip:+15551234567@sip.example.com SIP/2.0
Via: SIP/2.0/UDP carrier.example;branch=z9hG4bK-7c3d4
From: "ANON" <sip:anonymous@carrier.example>;tag=aa11
To:   <sip:+15551234567@sip.example.com>
Call-ID: 9c3e2b…@carrier.example
CSeq:   1 INVITE
Content-Type: application/sdp
Content-Length: 231

v=0
o=- 1 1 IN IP4 203.0.113.10
s=-
c=IN IP4 203.0.113.10
t=0 0
m=audio 24000 RTP/AVP 9                        ← G.722 only
a=rtpmap:9 G722/8000
a=sendrecv
```

Our server:

```
SIP/2.0 488 Not Acceptable Here
Via: SIP/2.0/UDP carrier.example;branch=z9hG4bK-7c3d4
From: "ANON" <sip:anonymous@carrier.example>;tag=aa11
To:   <sip:+15551234567@sip.example.com>;tag=bb22
Call-ID: 9c3e2b…@carrier.example
CSeq:   1 INVITE
Reason: SIP;cause=488;text="no shared audio codec"
Content-Length: 0
```

**Diagnosis.** The carrier offered only G.722. Our server accepts PCMU/PCMA (+ Opus for WebRTC side, but SIP trunks rarely advertise Opus) and does not include G.722. SDP negotiation fails; RFC 3264 §6 requires 488 when no codec intersects.

**Fix (pick one):**

1. Add G.722 to our acceptable list (`allow=ulaw,alaw,g722` in Asterisk `pjsip.conf`, `codec_prefs` in Kamailio, `codecs:` in LiveKit SIP ingress). G.722 is wideband at 64 kbps; cheap to transcode.
2. Negotiate with the carrier to offer PCMU first; most will. Most US PSTN trunks are PCMU-first by default.

**Verification that the fix landed.** Replay the INVITE and inspect the SDP answer; confirm `a=rtpmap:9 G722/8000` appears and the response is `200 OK`.

### 2.4 Failure trace #2 — `200 OK` but no RTP (early-media / NAT black-hole)

```
INVITE → us
SIP/2.0 100 Trying →
SIP/2.0 183 Session Progress →   (SDP answer with c=IN IP4 10.0.1.5 ← private!)
RTP flows on port 10000 UDP → SILENCE
SIP/2.0 200 OK →
ACK ←
... call establishes but caller hears nothing ...
BYE ← (after 30 s timeout)
```

Our outbound 183 advertised `c=IN IP4 10.0.1.5`, a private IP. The carrier can't route RTP to it. The signaling continues to work because SIP went through our public NAT'd socket; media doesn't, because SDP carries the un-NAT'd private address.

**Diagnosis clues.**

- One-way audio (or complete silence) in a call where signaling succeeds is almost always a NAT/SDP problem.
- Running `tcpdump -nn -i any udp port 10000` on our media server should show *inbound* RTP from the carrier but no stream going out — or the reverse.
- `sngrep -c` colors the SDP connection address; private-IP lines stand out.

**Fix.** Put the SFU / media server behind an SBC that rewrites SDP (symmetric RTP + `rport` + `nat=yes`), **or** set the stack's `external_media_address` to the server's public IP, **or** use an SBC with ICE/TURN support. For Asterisk: `pjsip.conf` → `local_net` + `external_media_address`; for Kamailio: `rtpengine`/`rtpproxy`.

### 2.5 Failure trace #3 — `407 Proxy Authentication Required`

```
us → carrier (OUTBOUND):     INVITE sip:+15551234567@carrier.example SIP/2.0
carrier → us:                SIP/2.0 407 Proxy Authentication Required
                             Proxy-Authenticate: Digest realm="carrier.example",
                                nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093",
                                algorithm=MD5, qop="auth"
us → carrier:                ACK
us → carrier (RE-SEND):      INVITE … SIP/2.0
                             Proxy-Authorization: Digest username="trunk-id-123",
                                realm="carrier.example",
                                nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093",
                                uri="sip:+15551234567@carrier.example",
                                response="<md5 digest>", algorithm=MD5, qop=auth, nc=00000001,
                                cnonce="0a4f113b"
carrier → us:                SIP/2.0 407 Proxy Authentication Required  ← again!
```

**Diagnosis.** The carrier is still rejecting after our digest response. The usual causes, in order of likelihood:

1. **Wrong password or username.** Most trunks use the account/trunk ID as the SIP username and a shared secret as the password. Confirm they match what the trunk provisioning UI shows *right now* (operators silently rotate).
2. **Clock skew.** Some digest implementations hash the current timestamp into `nonce`. More than a few minutes of clock drift breaks auth. `chronyc tracking` → confirm NTP is healthy.
3. **Wrong `realm`.** If the stack is caching an old realm and the carrier moved it, the response hash is computed over the stale realm.
4. **Nonce reuse.** Reusing a nonce value in a retry hits `407` with a `stale=true` parameter in `Proxy-Authenticate` — look for that in the second challenge; if present, your UA failed to compute a fresh nonce count.
5. **IP-based ACL mismatch.** The trunk provisioning expects traffic from IP X; your outbound NAT is IP Y.

**Fix.**

- If 1–3, update credentials / sync clock / clear cache.
- If 4, bounce the stack and re-authenticate (nonce state is in-memory).
- If 5, this is usually the *actual* answer: ask the carrier what source IP they expect and align your egress.

### 2.6 Tooling

| Tool | Where it shines |
|---|---|
| `sngrep` | Live, keyboard-driven SIP capture on the host. Colorized call-flow ladder diagrams. The default first tool. (`https://github.com/irontec/sngrep`) |
| Wireshark | Full packet decode, RTP stream extraction, playback of captured audio (G.711, G.722, Opus with the Opus dissector). Use when `sngrep` tells you "something is wrong with the SDP body." (`https://www.wireshark.org/`) |
| `tcpdump` | Capture the pcap to feed into Wireshark on another machine. Standard incantation: `tcpdump -nn -i any -s 0 -w /tmp/sip.pcap port 5060 or port 5061 or udp portrange 10000-20000`. |
| `pjsua` (CLI) | Reproduce a call from the shell. Essential when carrier support says "it's on your end" and you need to prove otherwise with a minimal client. (`https://docs.pjsip.org/`) |
| Asterisk `sip set debug on` / `pjsip set logger on` | Dump SIP to the Asterisk console. Add a filter: `pjsip set logger pcap /tmp/call.pcap`. |
| Kamailio `sipdump` / `siptrace` | Durable capture into HOMER / a local file. (`https://www.kamailio.org/docs/modules/stable/modules/siptrace.html`) |
| HOMER | Correlated SIP + RTP trace aggregator. Shines across multi-hop paths. (`https://github.com/sipcapture/homer`) |
| Twilio call debugger | Twilio's console surfaces the SIP exchange when the trunk is Twilio. Use this **first** if the trunk is theirs; the data is already correlated with your call SID. (`https://console.twilio.com/`) |
| LiveKit SIP logs | `livekit-sip` emits JSON events for each SIP transaction; scrape into your log pipeline. (`https://docs.livekit.io/sip/`) |

Default flow: `sngrep` → identify the call → press `F2` to export the single call as pcap → open in Wireshark for the SDP body and RTP stream.

### 2.7 A bringup-sanity command list

Before you debug anything, run these four to rule out simple causes:

```bash
# 1. Can your host even talk SIP to the carrier?
#    (change the method + URI; trunks will respond 200 OK or 405 to OPTIONS)
sipsak -s sip:sip-trunk.carrier.example

# 2. NTP healthy?
chronyc tracking | grep "Last offset"       # should be <100 ms

# 3. Right source IP?
curl -s https://api.ipify.org
#    compare to the IP the carrier has whitelisted

# 4. UDP/5060 open outbound?
nc -u -v -z sip-trunk.carrier.example 5060
```

### 2.8 A systematic triage script

When you get paged, follow this order:

1. **Call-ID the user gave you → `sngrep` → export pcap.** Everything else keys off the pcap.
2. **Identify the final response.** 488, 480, 486, 487 (CANCELed), or 408 point in different directions — don't start fixing before you know which.
3. **Look at the SDP bodies.** For `488` compare offer vs capability. For 200 OK + silence, compare the `c=` line to the actual host IP.
4. **Check both directions of RTP.** One-way audio is a different bug family than no-audio.
5. **Only then look at Via/Contact/From headers.** 90 % of real bugs are in SDP or auth; header-level bugs are the long tail.
6. **Reproduce with `pjsua`.** If you can't reproduce from a known-good client to the same trunk, the problem is upstream (carrier) rather than in your stack.

## 3. Validation steps

A finished debug write-up should answer each of these:

1. **Trace location.** Paste or attach the SIP trace (sanitized). Reviewers need to see the actual messages, not a narrative.
2. **Call-ID + timestamp.** Every finding anchors to a specific call. "The trunk is broken" is not a finding; "Call-ID `9c3e2b…` at 2026-01-14T03:12:04Z returned 488 Not Acceptable Here" is.
3. **Final response code.** Name it and its class.
4. **Root cause.** One sentence. Not "we think" — "the SDP answer advertised c=IN IP4 10.0.1.5 (private), so the carrier could not route RTP."
5. **Fix.** Specific, reproducible — a config diff, not a verb.
6. **Regression test.** How will you detect this recurring? Alert on `488` rate per trunk; alert on calls where `200 OK` is followed by < 100 RTP packets.
7. **Blast radius.** How many calls were affected while the bug was live? (SBC logs or CDRs give you this.)

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Trace reading | 25 % | Identifies method + response-code + SDP body + direction of each transaction | Correctly identifies dialog identifiers (Call-ID + From-tag + To-tag) and transaction state |
| Root-cause isolation | 25 % | One sentence identifying *which SIP exchange* and *which field* is wrong | Isolates to the specific line of SDP or the specific header |
| Fix | 15 % | Names a concrete config change (file, key, value) | Includes a rollback plan and an estimated blast radius during the fix |
| Tooling | 10 % | Candidate used ≥2 tools: a live tracer (sngrep) and a pcap analyzer (Wireshark) | Shows use of `pjsua` or equivalent to reproduce from a known-good client |
| Codec/SDP literacy | 10 % | Identifies PCMU/PCMA/G.722/Opus from `a=rtpmap:` and notes the `c=` line | Discusses `ptime`, DTMF (`telephone-event`), CN, and RTP port range |
| Authentication | 5 % | Reads digest challenge/response; flags realm/nonce/timestamp drift | Shows how to force re-auth or clear a cached realm |
| NAT/media-plane | 5 % | Recognizes public vs private `c=` lines; one-way audio as SDP/NAT | References symmetric RTP, rport, or SBC rewriting |
| Regression plan | 5 % | Names a metric + an alert threshold | Alert ships with the fix; includes a runbook link |

Below 70 % is a fail-and-redo. The most common sub-70 failure is identifying *that* a call failed without naming the specific SIP exchange or SDP field that broke.

## 5. Common mistakes

- **Starting with Wireshark.** Wireshark is a packet tool; SIP is a dialog. `sngrep`'s call-flow view surfaces the exchange in the shape you have to reason about. Go to Wireshark once you know which call and which direction.
- **Reading the first error you see.** A SIP trace often has retransmissions and interim errors. The *final* response (2xx/4xx/5xx/6xx) is the one that matters.
- **Blaming the carrier before reproducing.** Many "carrier" issues are our side. Reproduce with `pjsua` from a different source network; if the bug follows the carrier, escalate; if it follows our source IP, it's ours.
- **Fixing the symptom.** "Call drops at 30 s" is a symptom. Not getting the ACK after a 200 OK is the cause (RFC 3261 §17.1.2 — Timer H expires at ~32 s). Trace the missing ACK, not the drop.
- **Forgetting to look at RTP.** Signaling-only debuggers miss "it connected but there's no audio." Always confirm RTP flows in both directions with `tcpdump` or an SBC-side meter.
- **Ignoring clock skew.** Digest nonces can incorporate timestamps; NTP drift breaks auth in surprising ways.
- **Changing codec order without reloading.** Asterisk `allow=`/`disallow=` requires a config reload for a channel driver. Edits don't apply to in-flight dialogs.
- **Leaving "noisy" X-headers in the ask to the carrier.** Some SBCs strip X-headers; others do not. Don't put PII or secrets in them.
- **Treating 183 Session Progress as "optional noise."** Some carriers deliver *all* ringback audio inside the 183 (early media). If your code only wires audio after 200 OK, you miss it.
- **Using `TCP` when the carrier wants `UDP`.** Trunks that negotiate transport via NAPTR/SRV may not list TCP at all; many US SIP trunks are UDP-only. Verify with `dig NAPTR carrier.example` or the trunk provisioning page.
- **Not sanitizing traces before sharing.** SIP traces contain phone numbers (PII), credentials, and sometimes session keys. Redact before pasting into tickets.

## 6. References

Primary — standards:

- RFC 3261 — SIP: Session Initiation Protocol — `https://datatracker.ietf.org/doc/html/rfc3261`
- RFC 3262 — Reliability of Provisional Responses (PRACK) — `https://datatracker.ietf.org/doc/html/rfc3262`
- RFC 3264 — Offer/Answer Model with SDP — `https://datatracker.ietf.org/doc/html/rfc3264`
- RFC 3263 — Locating SIP Servers — `https://datatracker.ietf.org/doc/html/rfc3263`
- RFC 3515 — SIP REFER Method — `https://datatracker.ietf.org/doc/html/rfc3515`
- RFC 3550 — RTP — `https://datatracker.ietf.org/doc/html/rfc3550`
- RFC 3611 — RTCP Extended Reports (XR) — `https://datatracker.ietf.org/doc/html/rfc3611`
- RFC 3665 — SIP Basic Call Flow Examples — `https://datatracker.ietf.org/doc/html/rfc3665`
- RFC 5806 — Diversion Indication in SIP — `https://datatracker.ietf.org/doc/html/rfc5806` (REFER-related call-flows)
- RFC 4733 — RTP Payload for DTMF Digits — `https://datatracker.ietf.org/doc/html/rfc4733`
- RFC 7118 — WebSocket as a Transport for SIP — `https://datatracker.ietf.org/doc/html/rfc7118`
- RFC 8866 — SDP — `https://datatracker.ietf.org/doc/html/rfc8866`

Tooling:

- sngrep — `https://github.com/irontec/sngrep`
- Wireshark — `https://www.wireshark.org/`
- pjsua (PJSIP CLI) — `https://docs.pjsip.org/en/latest/pjsua2/intro.html`
- HOMER (SIP capture) — `https://github.com/sipcapture/homer`
- Asterisk PJSIP — `https://docs.asterisk.org/Configuration/Channel-Drivers/SIP/`
- Kamailio siptrace — `https://www.kamailio.org/docs/modules/stable/modules/siptrace.html`
- Twilio console / debugger — `https://console.twilio.com/`
- LiveKit SIP — `https://docs.livekit.io/sip/`

Standards / policy anchors referenced indirectly (used when sanitizing traces or when the trace is itself regulated):

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Source policy note. The example traces in §2.3–2.5 are synthesized from the RFC call-flow examples (RFC 3665) plus typical carrier behaviors; no real customer data is used. Carrier-specific header patterns (`P-Asserted-Identity`, `Diversion`, `Remote-Party-ID`) vary by trunk; verify against your carrier's SIP interop document before quoting externally.
