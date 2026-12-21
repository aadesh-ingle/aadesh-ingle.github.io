# The Model Is the Easy Part

Date: June 2, 2026
Tags: #production, #engineering, #agents
Canonical: https://aadesh-ingle.github.io/blog/the-model-is-the-easy-part/

In the AI systems I have worked on, the model invocation is small enough to understand in an afternoon. Most of the engineering work lives around it: permissions, policy, evals, observability, retries, and the boundary around which parts of a workflow the model may touch.

A capable model makes the first demonstration arrive quickly. Production adds partial permissions, stale records, malformed tool arguments, user corrections, and provider timeouts. Improving the model may help some of those cases, but it does not decide who can authorize a payment or how the system recovers after a tool fails halfway through a workflow.

The following questions now come before model selection in my reviews.

## The part no demo shows

A production path needs an answer for retries, stale records, partial permissions, user corrections, provider timeouts, and malformed tool arguments. It also needs an owner when the system cannot decide safely.

If I am reviewing an AI feature now, I ask for these before I ask which model it uses:

**Questions that matter before the model choice**

**Failure:** What happens when the model returns nothing useful, calls the wrong tool, or times out halfway through a workflow?

**Authority:** Which actions can the model propose, and which actions require code, policy, or a human approval?

**Evidence:** What trace lets you reconstruct the prompt, retrieved context, tool calls, provider, model version, and final side effect?

**Regression:** Which real failures have been turned into tests, and which ones are still only stories in Slack?

_The answers do not need to be fancy. They need to exist._

Teams often plan to add those controls after launch. By then, production traffic is the only dataset and each fix happens under customer pressure. Tracing, evals, and recovery paths let the team learn from that traffic without treating every new case as an incident.

## Start from the user's day, not the capability

Projects lose time when a team begins with a capability and searches for somewhere to install it. I start by walking through the workflow: where work accumulates, what gets dropped, and which judgments depend on an experienced operator. That walkthrough may lead to an LLM, or it may lead to a queue and a form.

## Decide what the model is not allowed to decide

The most important architectural call in any system I've shipped was drawing the line between what the model proposes and what the code enforces. Anything involving money, compliance, or an irreversible action goes on the code side of the line. A prompt is a suggestion to a statistical process; it can drift with the next model version. Behavior that must never happen should be impossible, not unlikely. And "impossible" is spelled with an `if` statement, not with capital letters in the system prompt.

**The model proposes; code owns the blast radius**

| Case | Model can do | Code must own |
| --- | --- | --- |
| **Money** | Draft the negotiation language and explain the tradeoff. | Rate floors, ceilings, approvals, and final commit. |
| **Identity** | Suggest likely matches from messy input. | Canonical IDs, deduplication, and idempotency. |
| **Compliance** | Classify or summarize evidence. | Allowed actions, audit log, retention, and escalation. |

## Don't fight the model longer than the evidence supports

You can't out-prompt a wrong architecture. I've tried, and I wrote up how that went on a voice product. There's a version of persistence that's really just attachment to your first design. When production keeps producing the same class of failure and your fixes keep moving the needle less each time, the system is telling you something. Low ego is operationally useful here. Being comfortable deleting your own work is a competitive advantage in a field where the first version is usually wrong in some way you couldn't have predicted.

## The outer loop is the durable advantage

Model quality is a rented advantage. Whatever you have, your competitor can call the same API next quarter. What compounds is the loop around it: evals that tell you whether a change helped, observability that turns a vague complaint into a traceable failure, retrieval and context that improve with every correction, feedback from real usage flowing back into the system. Two teams with identical models will diverge completely on the strength of their outer loops. I've never seen prompt cleverness compound. I've watched eval suites do it.

The loop has to be outside the model to be useful. If the same prompt that generates the answer is also expected to enforce policy, validate tool calls, decide when to escalate, and explain whether it did a good job, the system has no independent instrument. The model can be part of judgment when the question is semantic. It should not be the only witness.

**What compounds after the first shipment**

| Case | Weak version | Strong version |
| --- | --- | --- |
| **Observability** | Save the final answer and hope it explains the run. | Trace prompt, context, tool calls, model version, cost, latency, and side effects. |
| **Guardrails** | Ask the model to behave in the system prompt. | Use code, schemas, policies, allowlists, and approval paths outside the model. |
| **Evals** | Read a few examples before release. | Run golden cases, deterministic checks, calibrated judges, and production sampling. |
| **Learning** | Fix incidents manually and move on. | Promote every painful incident into a named case or invariant. |

**What this post is in conversation with**

- [The Principles of Production AI](https://www.inngest.com/blog/principles-of-production-ai): Groups production AI work into evaluation, guardrails, and orchestration around the model call.
- [Datadog LLM guardrails best practices](https://www.datadoghq.com/blog/llm-guardrails-best-practices/): Treats guardrails as runtime checks with telemetry rather than instructions added to a prompt.
- [Lessons learned building agents in production](https://www.reddit.com/r/AI_Agents/comments/1t09uei/lessons_learned_building_agents_in_production/): A field report with the same blunt lesson: let the model reason; let the system enforce.

---

The models are capable and continue to improve. The engineering question remains: what does the application do when a model response is wrong, incomplete, or unsafe to execute? Permissions, policy code, traces, and evals determine whether the team catches that response before a user experiences the consequence.
