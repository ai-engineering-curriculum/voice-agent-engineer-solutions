# exercise-05 — Interrupt-Aware State-Machine Design — Reference Solution

## 1. Solution overview

A voice agent's behavior is implicit until you draw the state machine. "User is speaking," "agent is thinking," "agent is speaking," "both are speaking" — each has distinct correctness rules, and every voice-agent bug reported as "it talks over me," "it cuts itself off," "it replied to the wrong thing" is a transition the designer didn't name.

This exercise is a **design doc**: specify the agent's turn-taking state machine, its inputs, its transitions, its cancellation semantics, and the invariants that must hold. The deliverable is:

1. A labeled state diagram with explicit transitions keyed to concrete events (VAD edges, STT finals, LLM tokens, TTS frames, user audio).
2. A table of invariants that any implementation must satisfy.
3. A worked example of a barge-in trace walking through the states.
4. A grading rubric a reviewer can apply to any Pipecat/LiveKit/Vocode/managed-platform agent.

The grading rubric rewards getting the **transitions** right — especially the ones for cancellation, duplicate endpoints, and overlapping speech — over any specific naming of states.

## 2. Implementation

### 2.1 The six states

```
          ┌────────────────┐
          │     IDLE       │  no active turn; waiting for audio
          └──────┬─────────┘
                 │ user_speech_start
                 ▼
          ┌────────────────┐
          │   LISTENING    │  capturing user audio; partial STT
          └──────┬─────────┘
                 │ user_speech_end + turn_confirmed
                 ▼
          ┌────────────────┐
          │   THINKING     │  STT final + LLM streaming (pre-TTS)
          └──────┬─────────┘
                 │ first LLM token ready for TTS
                 ▼
          ┌────────────────┐
          │   SPEAKING     │  TTS streaming audio to the transport
          └──┬────────────┬┘
             │            │ user_speech_start (barge-in)
             │            ▼
             │  ┌────────────────────┐
             │  │ INTERRUPTED        │  TTS flushing; LLM cancelled;
             │  │                    │  recording truncated assistant text
             │  └──────┬─────────────┘
             │         │ user_speech_start acknowledged
             │         ▼
             │     (re-enter LISTENING)
             │
             │ TTS finished + no pending speech
             ▼
          ┌────────────────┐
          │     IDLE       │
          └────────────────┘

(parallel)
          ┌────────────────┐
          │   TOOL_WAIT    │  LLM called a tool; waiting for result
          └────────────────┘
```

Six logical states — **IDLE**, **LISTENING**, **THINKING**, **SPEAKING**, **INTERRUPTED**, **TOOL_WAIT** — plus a `COMPLETED` terminal reached when the call ends. TOOL_WAIT is "parallel" because the LLM can be waiting on a tool while the agent is also SPEAKING (progress fillers; see exercise-06).

### 2.2 Events

| Event | Source | Carries |
|---|---|---|
| `user_speech_start` | VAD | timestamp, confidence |
| `user_speech_end` | VAD | timestamp |
| `turn_confirmed` | semantic turn detector | tokens seen so far, probability |
| `stt_partial` | STT | text, is_stable |
| `stt_final` | STT | text, alignment |
| `llm_token` | LLM adapter | text chunk |
| `llm_tool_call` | LLM adapter | name, arguments, call_id |
| `tool_result` | tool runtime | call_id, payload |
| `tts_audio` | TTS | audio chunk, aligned text offset |
| `tts_finished` | TTS | last chunk flag |
| `transport_disconnect` | transport | reason |
| `cancel` | internal | reason |

The state machine consumes **only these events**. Anything else (e.g., "hey I think the user said something") must first be reduced to one of them so the transitions stay auditable.

### 2.3 Transition table

| From | Event | To | Side effects |
|---|---|---|---|
| IDLE | `user_speech_start` | LISTENING | open turn `T`; start STT |
| LISTENING | `stt_partial` | LISTENING | log partial (not fed to LLM) |
| LISTENING | `user_speech_end` | LISTENING (hold) | wait for `turn_confirmed` |
| LISTENING | `turn_confirmed` | THINKING | fire LLM with STT final + context |
| LISTENING | `user_speech_start` again (double-start) | LISTENING | extend turn; log event; no action |
| LISTENING | `transport_disconnect` | IDLE/COMPLETED | emit `cancel`; drop partial |
| THINKING | `llm_token` (first chunk w/ speakable boundary) | SPEAKING | start TTS |
| THINKING | `llm_tool_call` | TOOL_WAIT (parallel) | execute tool; may also enter SPEAKING with filler |
| THINKING | `user_speech_start` | INTERRUPTED | cancel LLM; preserve any committed text |
| SPEAKING | `tts_audio` | SPEAKING | forward to transport; track alignment |
| SPEAKING | `tts_finished` | IDLE | append full assistant turn to context |
| SPEAKING | `user_speech_start` | INTERRUPTED | stop TTS; preserve audio alignment up to current offset |
| SPEAKING | `llm_tool_call` mid-reply | TOOL_WAIT (parallel) | stream filler; resume with result |
| TOOL_WAIT | `tool_result` | THINKING | feed result into LLM; continue generation |
| TOOL_WAIT | `user_speech_start` | INTERRUPTED | mark tool call as side-effected; surface in next turn |
| INTERRUPTED | `user_speech_start` acknowledged | LISTENING | compute truncated assistant transcript; append to context with marker |
| any | `transport_disconnect` | COMPLETED | flush, close session |
| any | `cancel` | IDLE or COMPLETED | documented per reason code |

### 2.4 Invariants

Any implementation (Pipecat, LiveKit, Vocode, Retell, custom) must satisfy these invariants:

1. **I1 — No overlapping assistant audio across turns.** At any instant, at most one TTS stream is active. Re-entering SPEAKING from INTERRUPTED means the prior stream is fully flushed, not fading out in parallel.
2. **I2 — Context matches what the user heard.** The assistant message appended to the LLM context is the text that *actually* played, not the text the LLM *intended* to play. This is the single most frequent bug after an interruption — see §2.6 for the math.
3. **I3 — No zombie LLM requests.** Every LLM call initiated in THINKING either completes into SPEAKING or is cancelled in INTERRUPTED; it never completes silently into a context the user never heard.
4. **I4 — Tool side effects are recoverable.** If a tool call is in-flight when the user barges in, the tool runs to completion; its result is recorded; the agent surfaces the result on the next turn with a marker (`system.note: "prior lookup returned X; want to use it?"`).
5. **I5 — Turn boundaries are totally ordered.** Two turns never interleave. If a new user utterance arrives before the prior assistant turn has finished, the prior turn is closed with `INTERRUPTED` first; there is no "two open turns."
6. **I6 — Semantic turn detection is required for human-like behavior.** Relying on VAD alone (fire on silence > N ms) closes the turn on natural mid-sentence pauses. The state machine's LISTENING → THINKING transition requires `turn_confirmed`, not just `user_speech_end`.
7. **I7 — Cancellation is deterministic.** Every `cancel` carries a reason code (`barge_in`, `timeout`, `transport_disconnect`, `tool_error`, `safety_block`). The reason code is persisted in the trace and drives the resume policy.
8. **I8 — No wall-clock in the state machine.** Timeouts (e.g., "no TTS in 3 s → emit `cancel(tool_timeout)`") are modeled as events, not inline sleeps. This makes the machine replayable (see §3 validation).
9. **I9 — Idempotent entry side effects.** Entering LISTENING twice (e.g., user starts speaking, briefly stops, starts again) does not spawn a second STT connection; the state's `enter` action is idempotent.
10. **I10 — Observable transitions.** Every transition emits a trace event that includes (from, to, cause, timestamp). This is the artifact for audit and debugging.

### 2.5 Worked example — barge-in with tool side effect

User asks "cancel my flight to Denver," the agent starts a tool call, begins speaking a reassurance filler ("one sec while I look that up…"), then the user barges in mid-filler to say "wait, make it Chicago."

```
t      state        event                                   note
0.00   IDLE         user_speech_start                       T1 opens; STT starts
0.65   LISTENING    stt_partial "cancel my flight"           not fed to LLM
1.30   LISTENING    user_speech_end                          wait for turn_confirmed
1.45   LISTENING    turn_confirmed "cancel my flight to Denver"
                →   THINKING                                 LLM fires
1.90   THINKING     llm_tool_call cancel_flight(dest=DEN)    call_id=c1
                →   TOOL_WAIT                                tool runs in background
1.95   THINKING     llm_token "one sec while I look that up"
                →   SPEAKING                                 filler
2.40   SPEAKING     tts_audio (filler, aligned offset=0.6s)
3.10   SPEAKING     user_speech_start                        barge-in
                →   INTERRUPTED                              stop TTS; LLM cancelled
                                                             truncated assistant = "one sec while"
                                                             (I2) append to context, not the full filler
                                                             (I4) c1 still executing — record it
3.15   INTERRUPTED  user_speech_start acknowledged
                →   LISTENING                                new turn T2 opens
3.80   LISTENING    turn_confirmed "wait make it Chicago"
                →   THINKING                                 LLM sees:
                                                             - T1 user: "cancel my flight to Denver"
                                                             - T1 assistant (truncated): "one sec while"
                                                             - tool.result (c1): "DEN cancelled"
                                                             - T2 user: "wait make it Chicago"
                                                             - system.note: "prior tool cancel_flight(DEN) succeeded"
4.20   THINKING     llm_token "The Denver cancellation already went through..."
```

The two subtle moves: the assistant text in context is *"one sec while"* (what played), not *"one sec while I look that up"* (what was generated); and the cancel-flight tool result is surfaced as a system note in the next turn, so the model can apologize and correct if the user didn't want the Denver cancellation after all.

### 2.6 Computing the truncated assistant transcript

When SPEAKING → INTERRUPTED, you need the number of characters (or tokens) that actually played. Two approaches:

- **Alignment-aware** (preferred). If the TTS emits timestamps or word-aligned frames (Cartesia, ElevenLabs, PlayHT all support some form of this), use the last played audio chunk's aligned text offset.
- **Buffer-estimated** (fallback). If no alignment is available, estimate from the TTS output bytes consumed by the transport: `played_chars ≈ generated_chars × (ms_played / ms_total_so_far)`. Round down; a slightly under-truncated transcript is safer than over-truncated.

In both cases, append the truncated text with a marker (e.g., `role=assistant, content="one sec while", stopped_reason="user_interrupt"`) so the next LLM turn sees the stop condition explicitly.

### 2.7 Overlapping-speech policy

Realistic conversations have brief overlaps that aren't true barge-ins (backchannels: "mhm," "yeah"). Policy knobs:

- **Minimum overlap duration.** Below `~300 ms` of detected user speech, treat as backchannel; don't transition to INTERRUPTED.
- **Minimum assistant utterance.** Don't honor a barge-in in the first `~200 ms` of a reply (users often start speaking before the agent begins, which otherwise fires an immediate false interrupt).
- **Energy / confidence threshold.** Require user-speech confidence above a floor to count.

All three are per-product tunables. Record the chosen values in the implementation and surface them in the trace so false-interrupt rates can be diagnosed.

### 2.8 Threat and governance alignment

- **OWASP ML Top 10 — ML01:2023 Input Manipulation Attack.** The STT final feeds the LLM in THINKING; a hostile user can use barge-ins to split an instruction across turns (e.g., "transfer… [agent reply] …my money"). The state machine's turn trace makes this visible; moderation should operate on the full turn context, not just the latest `stt_final`.
- **MITRE ATLAS — AML.T0054 LLM Prompt Injection (direct) / AML.T0055 Jailbreak Direct Prompt Injection.** Named transitions mean a reviewer can confirm no transition quietly drops the system prompt, and that TOOL_WAIT → INTERRUPTED preserves the tool's authorization check.
- **NIST AI RMF — Measure 2.5 (test validity), Measure 2.7 (human-AI configuration).** The transition table is the test matrix: every row must have a passing integration test. The invariants are the properties you fuzz-test (see §3).

## 3. Validation steps

1. **Enumerate transitions.** Every row in §2.3 has a test name. A test harness feeds a sequence of events into a reference state machine and asserts the resulting state + side effects.
2. **Invariant property tests.** Random sequences of events for N seconds (say, 500 events); after each event, assert I1–I10 hold. Any violation is a bug.
3. **Barge-in fuzz.** Inject a `user_speech_start` at every possible millisecond offset during a SPEAKING state (bucketed). The resulting INTERRUPTED state must leave the context with a valid truncated assistant message and a correct resume into LISTENING.
4. **Double-endpoint test.** Two `user_speech_start` events 50 ms apart must not open two LISTENING states (I9).
5. **Tool-during-barge test.** Trigger a TOOL_WAIT → INTERRUPTED path; assert the tool's eventual `tool_result` is appended to the cancelled turn's trace and surfaced as a system note on the next turn (I4).
6. **Replay test.** Capture event traces from live sessions; replay through the state machine; the resulting trace matches the captured trace. Any non-determinism indicates a wall-clock leak (I8).
7. **Framework conformance.** Walk the state machine against the Pipecat (exercise-01), LiveKit (exercise-02), Vocode (exercise-03), and managed-platform (exercise-04) implementations; identify where each framework satisfies or deviates from the invariants.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| State enumeration | 10 % | Six named states + reason codes for COMPLETED | Separate TOOL_WAIT variants (fast vs long-running) |
| Event vocabulary | 10 % | All events in §2.2 named and typed | Timeout events modeled explicitly (no wall-clock sleeps) |
| Transition table | 15 % | Every event has a defined transition from every state (or an explicit "ignore") | Double-event and out-of-order cases covered |
| Invariants | 15 % | I1–I6 stated and defended | All ten invariants + property-test skeleton |
| Barge-in semantics | 15 % | Truncated assistant transcript strategy defined | Alignment-aware implementation shown |
| Tool-interleaving semantics | 10 % | TOOL_WAIT models interrupts and late results | Side-effect recovery policy documented |
| Overlap policy | 5 % | Backchannel / minimum-overlap knobs defined | Numbers chosen with recorded rationale |
| Governance tie | 10 % | OWASP/ATLAS/NIST references with hooks | Moderation and authorization placement explicit |
| Worked example | 10 % | At least one trace end-to-end | Multiple traces including tool side effects |
| Validation plan | 10 % | Property tests + transition tests named | Replay/fuzz harness sketched |

Below 70 % is a rewrite. The deadliest failures: (a) not modeling INTERRUPTED (then I2 silently fails and the LLM thinks it said things the user never heard), and (b) using wall-clock sleeps inside the state machine (kills replay and audit).

## 5. Common mistakes

- **One state too few.** Collapsing SPEAKING and INTERRUPTED into "SPEAKING with a cancel flag." Interrupt semantics (truncation, context update) are distinct and deserve a named state.
- **No TOOL_WAIT.** Tool calls get baked into THINKING or SPEAKING and the state machine can't express "tool still running after barge-in."
- **VAD-only turn detection.** Natural pauses close the turn. Require `turn_confirmed`.
- **Full-text context on interrupt.** Appending the LLM's intended reply to the context after a barge-in means the next turn's model confidently believes it said things the user never heard. This is the silent killer.
- **Wall-clock timeouts inside the state machine.** Hides non-determinism; breaks replay and tests.
- **No reason codes on cancel.** You can't tell `barge_in` apart from `transport_disconnect` in postmortems.
- **Framework-specific state names.** Keep the state machine framework-agnostic; map it to Pipecat frames, LiveKit session events, or Vocode interrupts in a thin adapter layer.
- **Transitioning without emitting a trace event.** Audit falls apart; I10 fails.
- **Not pre-registering overlap policy.** Teams tune thresholds live and forget to document; false-interrupt rates become a mystery.

## 6. References

Primary official sources:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`
- W3C UI Events (event model inspiration) — `https://www.w3.org/TR/uievents/`
- Hierarchical state machines — Harel, *Statecharts: A Visual Formalism for Complex Systems* (background reading; the model used here is a flat FSM with an orthogonal TOOL_WAIT region).

Framework references that satisfy (or partly satisfy) this state machine:

- Pipecat — `allow_interruptions=True` on `PipelineTask`, `UserStartedSpeakingFrame`/`UserStoppedSpeakingFrame`, context aggregators (`.user()`, `.assistant()`). Docs: `https://docs.pipecat.ai/`
- LiveKit Agents — `AgentSession` interruption handling, turn detector plugins (`livekit.plugins.turn_detector`), truncated assistant replies in context. Docs: `https://docs.livekit.io/agents/`
- Vocode — `StreamingConversation` interrupt handling and endpointing configs. Docs: `https://docs.vocode.dev/`

Related exercises:

- exercise-01 — Pipecat pipeline (concrete implementation of this state machine).
- exercise-02 — LiveKit AgentSession (another concrete implementation).
- exercise-06 — Streaming tool calls (adds progress fillers to TOOL_WAIT).
- mod-106 — VAD, turn taking, barge-in (this exercise's prerequisite on turn detection fidelity).
- mod-109 — Latency budget (per-state wall-clock measurement).

Source-policy note. This is a design document; it does not quote vendor latency or accuracy numbers. The thresholds suggested in §2.7 are starting points framed as per-product tunables, not benchmarks. Invariants and transitions are grounded in framework docs cited above and in standard state-machine design practice.
