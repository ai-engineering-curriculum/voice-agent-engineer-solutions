# exercise-02 — Ship a LiveKit Agent with VoicePipelineAgent (AgentSession) and Interrupts — Reference Solution

## 1. Solution overview

LiveKit Agents is the open-source agent framework from LiveKit, built on top of LiveKit's WebRTC server. It provides two orchestration abstractions:

- **`VoicePipelineAgent`** — a composed STT → LLM → TTS pipeline with built-in VAD, interruption handling, and endpointing. In the current API this is wrapped by **`AgentSession`** / **`Agent`**.
- **`MultimodalAgent`** — a direct binding to a speech-to-speech model (e.g., OpenAI Realtime, Gemini Multimodal Live), used in mod-110 exercise-03.

This exercise builds the first: a classic cascaded voice pipeline hosted by a LiveKit agent worker, joined to a LiveKit room, with interruptions correctly wired. The grading rubric rewards:

- Correct **entrypoint** and **worker** lifecycle (`cli.run_app(WorkerOptions(entrypoint_fnc=...))`).
- Correct **session composition** (`AgentSession(vad=..., stt=..., llm=..., tts=...)` + an `Agent` subclass for instructions and tools).
- Correct **interruption semantics** (`allow_interruptions=True`, barge-in behavior verified).
- Clean **turn boundaries** (user-stopped-speaking → STT final → LLM → TTS; cancellation when a new user turn begins).
- Grounded references to the LiveKit Agents docs; no invented APIs.

<!-- verify-at-runtime: The LiveKit Agents 1.0 API (AgentSession + Agent) replaced the pre-1.0 VoicePipelineAgent constructor-based API. Class names below match the 1.0 docs at the time of writing; re-verify against the LiveKit docs in §6 before pinning versions. -->

## 2. Implementation

### 2.1 Install and bootstrap

LiveKit Agents is a Python package with plugin subpackages for each STT/LLM/TTS/VAD provider.

```bash
pip install \
  "livekit-agents[openai,deepgram,cartesia,silero,turn-detector]~=1.0" \
  "livekit-plugins-noise-cancellation~=0.2" \
  "python-dotenv"
```

Environment variables:

```bash
LIVEKIT_URL=wss://your-project.livekit.cloud
LIVEKIT_API_KEY=...
LIVEKIT_API_SECRET=...
OPENAI_API_KEY=...
DEEPGRAM_API_KEY=...
CARTESIA_API_KEY=...
```

### 2.2 The agent

```python
# agent.py
import logging
from dotenv import load_dotenv

from livekit import agents
from livekit.agents import (
    Agent,
    AgentSession,
    JobContext,
    RoomInputOptions,
    WorkerOptions,
    cli,
)
from livekit.plugins import (
    cartesia,
    deepgram,
    noise_cancellation,
    openai,
    silero,
)
from livekit.plugins.turn_detector.multilingual import MultilingualModel

load_dotenv()
log = logging.getLogger("voice-agent")


class VoiceAssistant(Agent):
    def __init__(self) -> None:
        super().__init__(
            instructions=(
                "You are a concise voice assistant. "
                "Reply in one or two short sentences. "
                "Do not use markdown, emoji, or bulleted lists. "
                "Speak naturally and conversationally."
            )
        )


async def entrypoint(ctx: JobContext) -> None:
    await ctx.connect()

    session = AgentSession(
        vad=silero.VAD.load(),
        stt=deepgram.STT(model="nova-3", language="en"),
        llm=openai.LLM(model="gpt-4o-mini"),
        tts=cartesia.TTS(voice="a0e99841-438c-4a64-b679-ae501e7d6091"),
        turn_detection=MultilingualModel(),
    )

    await session.start(
        room=ctx.room,
        agent=VoiceAssistant(),
        room_input_options=RoomInputOptions(
            noise_cancellation=noise_cancellation.BVC(),
        ),
    )

    await session.generate_reply(
        instructions="Greet the caller briefly and ask how you can help."
    )


if __name__ == "__main__":
    cli.run_app(WorkerOptions(entrypoint_fnc=entrypoint))
```

### 2.3 Running the agent

LiveKit Agents uses a worker/dispatch model: the worker registers with LiveKit and the server dispatches jobs (room joins) to it.

```bash
# first-time setup (downloads VAD/turn-detector model weights)
python agent.py download-files

# development mode: one worker, verbose logs
python agent.py dev

# production mode: workers scale horizontally
python agent.py start
```

To test: use the LiveKit Playground, the Agents Playground web app, or any LiveKit client SDK that joins the same project's room.

### 2.4 Why `AgentSession` and `Agent`

Before LiveKit Agents 1.0, the pipeline was constructed inline (`VoicePipelineAgent(vad=..., stt=..., llm=..., tts=..., chat_ctx=...)`). The 1.0 API splits concerns:

- **`AgentSession`** owns the **transport mechanics**: VAD, STT, LLM, TTS, turn detection, interruption behavior, audio routing to/from the room. It is reusable across agents.
- **`Agent`** owns the **behavior**: instructions (system prompt), tools (function calls), and lifecycle callbacks (`on_enter`, `on_exit`, `on_user_turn_completed`). Subclass it to encode agent personality and capabilities.

This separation makes agent **handoff** (exercise-07) a first-class operation: one session, multiple `Agent` instances swapped in with `session.update_agent(new_agent)`.

### 2.5 Turn detection: VAD vs semantic turn detector

LiveKit ships two turn-detection mechanisms:

- **VAD only** (`silero.VAD`). Fires an end-of-utterance after a configurable silence window. Fast, cheap, but cuts off users who pause mid-sentence.
- **Semantic turn detector** (`livekit.plugins.turn_detector.MultilingualModel` or `EnglishModel`). A small transformer model that classifies whether the user is likely done speaking given the last transcript tokens. Combined with VAD, it dramatically reduces false endpointing on natural speech ("I was thinking about… …canceling my order").

Both run. VAD provides the audio-level signal; the turn detector provides the semantic veto. If the turn detector says "user not done," the agent waits for more audio/text.

### 2.6 Interruptions (barge-in)

`AgentSession` enables interruptions by default. When VAD detects user speech while the agent is speaking:

1. The session fires a cancellation on the in-flight LLM + TTS.
2. TTS playback stops immediately (the audio track is muted for the remainder of the utterance).
3. The agent's chat context is updated with the **truncated** assistant reply — only the words that actually played, so the model's self-view matches what the user heard.
4. STT restarts on the new user turn.

You can tune interruption behavior via session parameters (see the LiveKit docs for exact flags — common knobs include whether short/noise bursts should count as interruptions, and a minimum assistant-speech duration before interruptions are honored).

### 2.7 Noise cancellation and input options

`RoomInputOptions(noise_cancellation=noise_cancellation.BVC())` applies LiveKit's Background Voice Cancellation plugin before VAD/STT see the audio. This matters for telephony calls where the far-side audio is noisy or includes agent-side TTS bleed.

For telephony specifically (SIP → LiveKit room), use `noise_cancellation.BVCTelephony()`, which is tuned for narrowband audio.

### 2.8 Adding tools

Tools (function calls) are methods on the `Agent` subclass decorated with `@function_tool`:

```python
from livekit.agents import function_tool, RunContext

class VoiceAssistant(Agent):
    def __init__(self):
        super().__init__(instructions="... as above ...")

    @function_tool
    async def lookup_order(
        self,
        context: RunContext,
        order_id: str,
    ) -> dict:
        """Look up an order by its ID."""
        # call your real backend here
        return {"order_id": order_id, "status": "shipped"}
```

The LLM sees the function's docstring and signature as the tool schema; return values are JSON-serialized into the next LLM turn. Streaming tool calls (exercise-06) are the orchestration counterpart.

### 2.9 Sessions, rooms, and dispatch

LiveKit's dispatch model deserves a diagram:

```
┌─────────────┐        ┌──────────────┐        ┌───────────┐
│ Client SDK  │──────▶│ LiveKit SFU  │◀──────│  Worker   │
│ (web/mobile)│        │ (WebRTC)     │        │ (agent.py)│
└─────────────┘        └──────────────┘        └───────────┘
      join room             dispatch job            registers
```

A worker registers with the LiveKit server at startup and accepts jobs. When a client joins a room, the server picks an available worker and calls its `entrypoint_fnc`. The worker joins the room as a participant and runs the `AgentSession`.

For scaling: run many workers (one per CPU is a reasonable default) behind the same registration. The server load-balances jobs across them. For telephony: use LiveKit's SIP gateway to bridge inbound/outbound PSTN calls into rooms; the agent code is unchanged.

### 2.10 Threat and governance alignment

- **OWASP ML Top 10 — ML01:2023 Input Manipulation Attack.** The `Agent` instructions are the system prompt — they are *not* a security boundary. Any privileged tool (payment, email send, PII read) must authorize against a server-side policy using the authenticated room participant identity, not something the model asserts.
- **MITRE ATLAS — AML.T0051 LLM Prompt Injection / AML.TA0043 Resource Development.** LiveKit's `Agent` subclass pattern makes it easy to insert a moderation callback in `on_user_turn_completed` that runs classifier or rule-based checks before the LLM sees the transcript.
- **NIST AI RMF — Map 2.2 (intended uses) and Measure 2.7 (human-AI configuration).** The `AgentSession` emits room events and metrics that are the audit substrate; forward them to the same observability pipeline you use for your LLM calls (see mod-109 exercise-02).

## 3. Validation steps

1. **Download model files.** `python agent.py download-files` succeeds; Silero VAD and turn-detector weights land on disk.
2. **Dev worker starts.** `python agent.py dev` registers with LiveKit and logs "worker registered".
3. **Join from Playground.** Join the agent's room from the LiveKit Agents Playground. Agent speaks the greeting within a reasonable time after audio is subscribed.
4. **Round-trip test.** Three turns, context retained ("my name is Mira" → "what's 2+2" → "what did I say my name was?" answers "Mira").
5. **Interruption test.** Prompt the agent to speak at length; interrupt mid-reply. Agent stops within one or two words. The next turn's context shows the truncated assistant reply, not the full intended one.
6. **Turn-detector test.** Speak with a natural mid-sentence pause longer than the VAD silence window. With the turn detector enabled, the agent should *not* respond until you finish the thought.
7. **Noise cancellation test.** Join from a noisy environment (coffee shop audio played aloud); interruptions should fire only on human speech, not on background noise.
8. **Tool call test.** Add a stub `lookup_order` tool; ask "look up order 123". Confirm the agent calls the tool and the next assistant reply uses the returned fields.
9. **Disconnect test.** Close the client tab. The agent session should terminate cleanly; the worker becomes available for the next job.

## 4. Rubric / review checklist

| Dimension | Weight | Passing bar | Stretch |
|---|---|---|---|
| Worker + entrypoint | 15 % | `cli.run_app(WorkerOptions(entrypoint_fnc=...))`; `ctx.connect()` called | Handles graceful shutdown + job prewarming |
| Session composition | 15 % | `AgentSession(vad, stt, llm, tts, turn_detection)` correctly wired | Uses semantic turn detector; configurable noise cancellation |
| Agent class | 10 % | Subclasses `Agent`; `instructions` set | Tools declared; `on_enter`/`on_exit` used |
| Interruptions | 15 % | Barge-in works; assistant context truncates to played text | Interrupt thresholds tuned; false interrupts on noise suppressed |
| Turn detection | 10 % | VAD + semantic turn detector both installed | Per-utterance configurable; metrics show false-positive/negative rate |
| Voice-first prompt | 5 % | Instructions forbid markdown, bullets, long replies | Explicit rules for numbers/URLs/dates |
| Tools | 10 % | Function tool compiles and is callable | Streaming tool calls + progress fillers (exercise-06) |
| Observability | 10 % | Metrics forwarded; room events logged | OpenTelemetry integration; per-stage TTFB dashboards |
| Security / governance | 10 % | Authorization decoupled from the prompt; OWASP/ATLAS/NIST reference | Moderation callback in `on_user_turn_completed` |

Below 70 % is a rewrite. Two deadliest failures: (a) relying on VAD alone for turn detection (agent clobbers natural pauses), and (b) relying on the system prompt for authorization decisions on privileged tools.

## 5. Common mistakes

- **Pre-1.0 API in a post-1.0 install.** Constructing `VoicePipelineAgent(...)` directly against the 1.0 package fails or is deprecated; use `AgentSession` + `Agent`.
- **Missing `await ctx.connect()`.** The entrypoint returns before the room is joined; no audio flows.
- **VAD only.** The agent interrupts users who pause naturally. Add the semantic turn detector.
- **Forgetting `download-files`.** The first live run downloads models while a user is already connected, producing a 10+ second cold start.
- **Omitting noise cancellation on telephony.** TTS bleed and line hum register as "user speech," firing phantom interruptions.
- **Markdown in `instructions`.** Same as Pipecat: TTS reads asterisks aloud. Keep voice-first style rules in the system prompt.
- **Trust in the prompt for tool permissions.** "Only use this tool for order lookups" is not a boundary; enforce in the tool body against authenticated participant identity.
- **No `on_participant_disconnected` handling for long-running sessions.** Workers can pile up zombie sessions if disconnects aren't observed.
- **Mixing `AgentSession` with the legacy `VoicePipelineAgent` import path.** Pick one API version; don't straddle.

## 6. References

Primary official sources:

- LiveKit Agents documentation — `https://docs.livekit.io/agents/`
- LiveKit Agents GitHub — `https://github.com/livekit/agents`
- LiveKit Agents quickstart — `https://docs.livekit.io/agents/start/voice-ai/`
- LiveKit AgentSession reference — `https://docs.livekit.io/agents/build/`
- LiveKit SIP (telephony bridge) — `https://docs.livekit.io/sip/`
- LiveKit turn detector model (open-source) — `https://github.com/livekit/agents/tree/main/livekit-plugins/livekit-plugins-turn-detector`
- Silero VAD — `https://github.com/snakers4/silero-vad`
- Deepgram streaming STT — `https://developers.deepgram.com/docs/getting-started-with-live-streaming-audio`
- Cartesia streaming TTS — `https://docs.cartesia.ai/`
- OpenAI Platform — chat completions — `https://platform.openai.com/docs/guides/text-generation`

Governance and threat frameworks:

- NIST AI Risk Management Framework — `https://www.nist.gov/itl/ai-risk-management-framework`
- OWASP Machine Learning Security Top 10 — `https://owasp.org/www-project-machine-learning-security-top-10/`
- MITRE ATLAS — `https://atlas.mitre.org/`

Related exercises:

- exercise-01 — Pipecat pipeline (direct compare point; both frameworks implement the same pattern with different abstractions).
- exercise-05 — Interrupt-aware state-machine design (formalizes what LiveKit's session state transitions look like).
- exercise-06 — Streaming tool calls (adds progress fillers while tools run).
- exercise-07 — Context, memory, and warm handoff (uses `session.update_agent` for runtime handoff).
- mod-107 — Telephony/WebRTC (LiveKit SIP + room transport details).

Source-policy note. This document references the public LiveKit Agents docs, SDK sources, and vendor documentation. No specific latency, cost, or reliability numbers are quoted; §3 asks you to measure them on your own setup. Re-verify class names and constructor signatures against the LiveKit docs cited above before pinning a version in production.
