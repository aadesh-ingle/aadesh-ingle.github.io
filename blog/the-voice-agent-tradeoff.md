# Trading Voice Quality for Reliability

Date: February 8, 2026
Tags: #voice, #agents, #engineering
Canonical: https://aadesh-ingle.github.io/blog/the-voice-agent-tradeoff/

One of our customers runs a recruitment product where candidates talk to an AI over voice. The whole pitch is a natural conversation where candidates feel heard while moving through their application. Instead, people were getting frustrated and dropping out mid-session. The voice itself sounded great, yet the agent kept failing to *do* things during the call: pulling up the right details or triggering the right action on screen. A polite, natural voice that ignores what you asked it to do feels worse than a slightly clunkier one that actually works.

The founder was worried, and he was right to be. When your entire product depends on trust inside a live conversation, broken actions kill it.

## Where prompt tuning stopped working

We had originally built the experience on OpenAI's Realtime API: speech in, speech out, with one fused model handling both the conversation and tool calls. Early demos looked impressive. Once real candidates used it, complaints clustered around actions that simply didn't fire. You could read the transcript afterward and everything looked smooth, except the screen change the candidate asked for had never happened. Other teams were hitting the same wall on the Realtime preview, including [Pipecat's documented tangle around Realtime function calling](https://github.com/pipecat-ai/pipecat/issues/917).

We started where everyone starts: rewriting the prompt and tightening the tool descriptions. Reliability ticked up slightly, then hit a hard ceiling. More prompt edits stopped producing any evidence that the single-model setup could meet what the product needed.

Comparing the two options (what [LiveKit's model architecture docs](https://docs.livekit.io/agents/models/) split into speech-to-speech versus chained pipelines) made the tradeoff plain:

| Architecture | What it wins | What it costs | Production risk |
| --- | --- | --- | --- |
| **Speech-to-speech realtime** | Lowest-feeling latency, natural turn shape, best demo. | Harder to inspect and steer intermediate decisions. | When tool calls misfire, the failure hides inside one fused session. |
| **Stitched STT -> LLM -> TTS** | Inspectable transcript, mature text tool calling, replaceable stages. | More moving parts and a noticeable beat of latency. | Latency and orchestration become your responsibility. |

## Spending a month on an uglier pipeline

We sat down with the founder and reframed the choice around why candidates showed up in the first place. A short pause before the agent spoke was survivable. A missed screen action broke the flow and caused candidates to hang up. Once everyone agreed that tool reliability came ahead of voice polish, the engineering decision got much simpler.

We dug into Pipecat and LiveKit, then spent about a month building a stitched-pipeline POC: speech-to-text, a text LLM handling tool calls, and text-to-speech on the way out. That gave us three components to operate in place of one, plus noticeably more latency.

To see if it actually helped, we wrote a rough internal test set of 50 statements a candidate might say during a session and checked whether each one triggered the right tool. Roughly 40 of 50 fired cleanly on the very first baseline pass. That number came from our own scrappy harness, so I wouldn't treat it like a public benchmark, yet it immediately gave us something we'd lacked on the Realtime path: failure patterns we could actually fix.

## What the 10 misses actually taught us

Those first 10 misses were way more valuable than the 40 passes, because most of them pointed straight to concrete fixes:

- **Overlapping tools:** Two tools described nearly the same candidate intent under slightly different names. Splitting or collapsing those boundaries and adding negative examples gives you a clean fix.
- **Missing screen state:** The model picked a tool that made sense for the spoken sentence, while ignoring what was currently on screen. Passing the visible UI state into the decision turn and validating transitions in code handles that directly.
- **Short, ambiguous utterances:** Brief replies depended heavily on the previous turn and the candidate's record, so keeping prior context inside the eval case alongside the latest line makes those failures testable.

The latency cost was real. Responses came back at around 1.2 seconds, which you could definitely feel compared to the Realtime API. We accepted that beat of silence with our eyes open because every piece of those 1.2 seconds became measurable.

Inside a fused speech model, "it felt sluggish" and "it picked the wrong tool" blurred together. Inside the stitched pipeline, every hop left a receipt. If STT dragged, we saw it in the timings. If the LLM burned time choosing a tool, we saw it. If TTS blocked playback or [turn detection](https://docs.livekit.io/agents/logic/turns/) cut in early, we could isolate that stage and tune it independently. That's the unglamorous upside of an uglier architecture: it gives you seams where you can attach instruments.

## Eighteen months later

We shipped the stitched pipeline and the reliability complaints stopped. That "temporary" compromise ended up running as the core of the product for about a year and a half, long past the point where anyone called it temporary.

Keep in mind that the 1.2-second beat only worked because candidates in a recruitment flow cared more about the screen doing the right thing than saving a fraction of a second on turn latency. A casual companion app or a rapid-fire support line could easily make the opposite call.

Realtime voice models have also improved a lot since we ran that POC. If I had to make the same architectural call today, I wouldn't coast on our old conclusion. I'd pull out those 50 candidate statements, run them against the current speech-to-speech models, and let fresh measurements settle it.
