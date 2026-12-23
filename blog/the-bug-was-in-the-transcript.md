# The Bug Was in the Transcript

Date: March 14, 2026
Tags: #voice, #evals, #data
Canonical: https://aadesh-ingle.github.io/blog/the-bug-was-in-the-transcript/

A caller complains: "it ended the call on me." If you jump straight to the call-end logic, you can easily burn an entire afternoon. When you actually pull the trace, you find the agent asked a confirmation question, the caller answered while TTS was still playing, the barge-in handler ignored the interruption, and the silence timer fired because the system thought nobody had spoken. Everything looked like a hang-up bug until the timestamps showed it was turn-taking state.

When normal backend code breaks, you get a stack trace pointing at a line number. When a voice agent breaks, you get a frustrated summary ("it didn't book the load", "it asked for my number three times"), a transcript, a tool-call log, and a sinking feeling. The failure lives somewhere across four subsystems that each swear they did their job.

Early on, my investigations dragged because I chased the wording of the complaint. After enough voice incidents across deployments, I stopped guessing and started reading every failing call in the exact same order.

## Walk the trace from audio to playback

A single voice turn passes through audio capture, speech-to-text, the model's decision, tool execution, text-to-speech, and audio playback. To the caller, a bug in any of those stages feels identical: the conversation went off the rails. Walking the evidence strictly downstream saves hours.

**1. Check the transcript against the audio intent.** Did the system actually *hear* what the caller said? Mangled company names and numbers transcribed with a dropped digit are classic culprits. If the transcript is wrong, stop right there. Nothing downstream had a shot, and editing the system prompt will never fix a hearing bug. Hearing failures belong in STT config, vocabulary hints, and entity lists.

**2. Check the decision against the transcript.** Given what STT handed it, was the LLM's move reasonable? Look closely at the tool calls: right tool, right arguments, right turn? If the agent heard cleanly and still picked badly, you finally have a genuine reasoning or prompting bug. In my experience this layer is guilty far less often than teams assume, and when it is, the fix is a prompt or policy change paired with an eval case.

**3. Check the tool result against the decision.** Plenty of times the model called the right tool with clean arguments and the backend handed back something stale, empty, or sluggish. The model then tried to improvise around bad data, which sounded to the caller like total confusion. The LLM takes the blame for API sins constantly; those bugs need timeouts, retries, and response validation in plain code.

**4. Check delivery and timing.** Hearing, reasoning, and backend data can all be spotless while the turn still collapses: the reply landed too late, talked right over the caller, or tripped an early hang-up. Plain transcripts hide timing failures completely because they record words without timestamps. You have to line up audio timestamps, response lifecycle events, and [turn-detection controls like VAD, endpointing, and interruption handling](https://docs.livekit.io/agents/logic/turns/). Real bugs here get subtle fast, from [cancelled responses throwing session errors](https://github.com/pipecat-ai/pipecat/issues/3755) to [realtime agents hanging after function calls](https://github.com/pipecat-ai/pipecat/issues/2179).

## Why the complaint misleads you

The same caller complaint can come from completely different owners, which is why logging user speech state, agent speech state, and barge-in decisions (like the checklist in [Hamming's interruption handling runbook](https://hamming.ai/resources/voice-agent-interruption-handling-runbook)) matters so much more than staring at the chat log:

| Complaint | Possible layer | Evidence to demand | Wrong fix |
| --- | --- | --- | --- |
| **"It ignored me"** | STT, interruption policy, or decision context. | Audio timestamp, partial transcript, agent speech state, barge-in decision. | Make the model apologize more. |
| **"It asked twice"** | Memory/context, stale tool result, or missed prior turn. | Conversation state before the second ask and tool result freshness. | Add "do not repeat yourself" to the prompt. |
| **"It booked wrong"** | Entity recognition, tool arguments, or backend validation. | Transcript entity, canonical ID lookup, tool payload, final write. | Tune voice naturalness. |
| **"It hung"** | Tool timeout, TTS playback, event loop, or session state. | Tool duration, cancellation events, response lifecycle, websocket close reason. | Change the greeting. |

The biggest trap in voice engineering is that the system prompt is always the easiest thing to edit. So whenever STT drops a word, an API times out, or barge-in misfires, someone adds another sentence to the prompt to patch around it. Eventually, you're sitting on a fragile wall of prompt instructions where one innocent edit breaks behavior that always belonged in STT config, backend code, or orchestration timers.

## Turn the call into a test before you close the ticket

Before closing out a voice incident, capture the caller's exact phrasing, the expected tool call or state transition, and an assertion for your test suite while the trace is still open. Callers who phrase something weirdly almost never stay one-offs; someone else will say it the same way soon enough, and that transcript is the cheapest regression test you'll ever get.
