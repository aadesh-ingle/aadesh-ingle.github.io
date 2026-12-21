# The Bug Was in the Transcript

Date: March 14, 2026
Tags: #voice, #evals, #data
Canonical: https://aadesh-ingle.github.io/blog/the-bug-was-in-the-transcript/

When a normal program fails, you get a stack trace pointing somewhere. When a voice agent fails, you get a complaint ("it ended the call on me", "it didn't book the load", "it asked for my number three times"), a transcript, a tool-call log, and a feeling of dread. The failure is in there somewhere, spread across four systems that each swear they did their job.

After working through these incidents across several voice deployments, I now inspect the same layers in the same order. The first investigations were slower because I followed the complaint rather than the event sequence.

## Read the layers in order

A voice conversation passes through audio capture, speech-to-text, the model's decision, tool execution, text-to-speech, and playback. Users experience failures at any of those layers as one conversation going wrong. I read the evidence in this order:

**First, the transcript against the audio intent.** Did the system *hear* what was said? Misrecognized entities are the classic: a company name mangled by STT, a number transcribed with a digit dropped. If the transcript is wrong, stop. Nothing downstream had a chance, and no prompt edit will fix a hearing problem.

**Second, the decision against the transcript.** Given what the system heard, was the LLM's move reasonable? This is where you check the tool calls: did it call the right tool, with the right arguments, at the right turn? A model that heard correctly and chose wrongly is a genuine reasoning or prompting failure. This is the only layer where prompt work is even relevant, and in my experience it's the guilty layer less often than people assume.

**Third, the tool result against the decision.** The model called the right thing and the backend returned something stale, empty, or slow. The agent then improvised around a bad answer, which reads to the user as confusion. The model takes the blame for the API's sins constantly.

**Fourth, the delivery.** Right hearing, right decision, right data, and the turn still failed: the response landed too late, talked over the caller, or the call-end logic fired early. Timing failures are invisible in transcripts, which only record what was said, not when. You need the timestamps, and you need to actually look at them.

The fastest way to waste an afternoon is to debug from the complaint label. "It ended the call on me" sounds like call-end logic until you find the agent asked a confirmation question, the caller answered during TTS playback, the interruption was ignored, and the silence timer fired because the system thought the user had not responded. The symptom was call ending. The bug was turn-taking state.

**Same user complaint, different owners**

| Case | Possible layer | Evidence to demand | Wrong fix |
| --- | --- | --- | --- |
| **"It ignored me"** | STT, interruption policy, or decision context. | Audio timestamp, partial transcript, agent speech state, barge-in decision. | Make the model apologize more. |
| **"It asked twice"** | Memory/context, stale tool result, or missed prior turn. | Conversation state before the second ask and tool result freshness. | Add "do not repeat yourself" to the prompt. |
| **"It booked wrong"** | Entity recognition, tool arguments, or backend validation. | Transcript entity, canonical ID lookup, tool payload, final write. | Tune voice naturalness. |
| **"It hung"** | Tool timeout, TTS playback, event loop, or session state. | Tool duration, cancellation events, response lifecycle, websocket close reason. | Change the greeting. |

_The complaint starts the investigation. It should not decide the fix._

**What this post is in conversation with**

- [OpenAI Realtime conversations guide](https://developers.openai.com/api/docs/guides/realtime-conversations): Documents the event flow connecting audio, text, function calls, and session state in a realtime conversation.
- [LiveKit turn detection documentation](https://docs.livekit.io/agents/logic/turns/): Documents VAD, endpointing, turn completion, interruption handling, and speech scheduling as separate controls.
- [Voice agent interruption handling runbook](https://hamming.ai/resources/voice-agent-interruption-handling-runbook): Provides a logging checklist for user speech state, agent speech state, interruption decisions, playback actions, and recovery.
- [Pipecat response_cancel_not_active issue](https://github.com/pipecat-ai/pipecat/issues/3755): A small but real example of interruption/cancel semantics turning into a fatal voice-session bug.
- [Realtime API bot hangs after function calls](https://github.com/pipecat-ai/pipecat/issues/2179): Shows why transcript, tool-call logs, event-loop behavior, and turn state all have to be read together.

## Where the fix belongs

Each layer requires a different kind of fix:

- Hearing failures want **config and vocabulary work** (STT hints, entity lists), not prompts.
- Decision failures want **prompt or policy changes**, and an eval case proving the change.
- Tool failures want **code**: timeouts, retries, validation on what comes back.
- Delivery failures want **orchestration tuning**: interruption thresholds, end-call conditions.

The prompt is often the easiest component to edit, so teams use it to compensate for failures in speech recognition, APIs, or turn timing. Those instructions accumulate until a later prompt change affects behavior that should have belonged to code or configuration.

## Preserve the failing call

The investigation ends by capturing the input phrasing, expected tool call or behavior, and an assertion for the suite. A caller's unusual phrasing can recur with another caller, and the transcript preserves the evidence needed to test it again.

The work resembles reading a flight recorder: align the transcript, tool events, and timestamps until the sequence makes sense. Voice failures include mishearing, wrong decisions, slow answers, and interruptions, so the transcript needs the surrounding event trace before it can explain the call.
