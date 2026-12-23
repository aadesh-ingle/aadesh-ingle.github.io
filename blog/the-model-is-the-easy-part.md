# The Model Is the Easy Part

Date: June 2, 2026
Tags: #production, #engineering, #agents
Canonical: https://aadesh-ingle.github.io/blog/the-model-is-the-easy-part/

In the AI systems I've worked on, the actual model call is small enough to read and understand in an afternoon. Almost all of the real engineering lives outside it: permissions, policy checks, evals, observability, retries, and the exact boundary around what the model is allowed to touch.

Good models make the first demo shockingly fast to build. Then production shows up with partial permissions, stale database records, malformed tool arguments, user corrections mid-flight, and upstream provider timeouts. Upgrading to a smarter model might help a couple of those edge cases, sure, though it still won't decide who is allowed to authorize a payment or how your backend cleans up after a tool fails halfway through a workflow.

Because of that, my code reviews on AI features look pretty boring now. Before I ask which model a feature uses, I ask what happens when the model times out, calls the wrong tool, or hands back garbage. I check which actions the model can propose on its own versus which ones need policy code or a human sign-off. Can we reconstruct the prompt, retrieved context, tool calls, provider, model version, and final side effect from a trace? And which painful production bugs have actually been turned into regression tests instead of living on as war stories in Slack?

Teams love promising they'll bolt those pieces on after launch. Wait until launch, though, and live customer traffic becomes your only test set, which means every bug fix happens under pressure while someone is waiting on an answer.

## Start from the workflow, then draw the line in code

Projects burn weeks when a team starts with a shiny capability and goes hunting for a workflow to wedge it into. I'd rather start by walking through the user's actual day: where work piles up, what gets dropped between handoffs, and which judgment calls currently depend on one experienced operator. Sometimes that walkthrough leads straight to an LLM. Sometimes it leads to a plain queue and a form, and you save yourself a lot of complexity.

When an LLM really does belong in the workflow, the most important call is separating what the model proposes from what your code enforces. Anything touching money, compliance, or an irreversible action belongs on the code side. A prompt is a polite suggestion to a probabilistic system, and it can drift the moment a provider ships a new checkpoint. Behavior that must never happen has to be structurally impossible, which means enforcing it with an `if` statement, schemas, and allowlists (Datadog's guide to [LLM guardrails](https://www.datadoghq.com/blog/llm-guardrails-best-practices/) treats them as runtime checks with telemetry, which is the right mental model). Shouting in all caps inside a system prompt won't save you.

| Case | Model can do | Code must own |
| --- | --- | --- |
| **Money** | Draft the negotiation language and explain the tradeoff. | Rate floors, ceilings, approvals, and final commit. |
| **Identity** | Suggest likely matches from messy input. | Canonical IDs, deduplication, and idempotency. |
| **Compliance** | Classify or summarize evidence. | Allowed actions, audit log, retention, and escalation. |

There's a related mistake I've made myself: fighting an architecture longer than the evidence justifies. You can't out-prompt a broken design. I tried to do that on a [voice product](/blog/the-voice-agent-tradeoff/) before admitting the setup itself was wrong. What feels like persistence in the moment is often just attachment to your first draft. When production keeps spitting out the same failure class and every prompt tweak moves the needle less than the last one, the system is trying to tell you something. Low ego helps a lot here. Being willing to delete your own code is a real advantage when first versions are almost always wrong in some way you couldn't see on day one.

## Why the outer loop compounds

Raw model quality is rented. Whatever frontier endpoint you're calling today, your competitor can wire up the exact same API next quarter.

What actually compounds is the outer loop you build around it: evals that tell you whether a change helped or broke something else, traces that turn a vague customer complaint into a reproducible failure, retrieval that sharpens as real corrections roll in, and feedback from daily usage wired back into your test suite. Two teams calling the exact same model will end up miles apart purely on the strength of those outer loops.

That loop has to live outside the model to mean anything. If the same prompt generating the answer is also trusted to enforce policy, validate tool payloads, decide when to escalate, and grade its own work, you have zero independent measurement. A model can help with semantic judgment when the question is fuzzy, as long as deterministic code, golden cases, and real production sampling hold the ground truth.

I've never seen clever prompting compound. It rots the moment you swap models. Turning a real incident into a named eval case survives model upgrades and keeps paying off every time someone opens a pull request.
