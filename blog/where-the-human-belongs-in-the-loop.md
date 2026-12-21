# Where the Human Belongs in the Loop

Date: November 8, 2025
Tags: #agents, #production, #craft
Canonical: https://aadesh-ingle.github.io/blog/where-the-human-belongs-in-the-loop/

"Human in the loop" often appears in a design as soon as an AI workflow feels risky. We use review steps in several pipelines, but the presence of a reviewer says little about whether the review improves safety or quality. That depends on which cases reach the person and what the system records after a correction.

## The failure mode

The default design sends every output to a reviewer. Throughput becomes limited by that queue, and a person facing mostly-correct work starts approving by habit. The organization continues paying for both automation and manual review without measuring how often the reviewer changes the result.

## The version that works

We treat reviewer attention as a limited system resource. High-confidence, reversible outputs can proceed, while uncertain cases and irreversible actions wait for a person. Sampling from the autonomous lane still matters because the team needs evidence that its confidence thresholds remain calibrated.

A correction helps future runs only when the team keeps the original output, the change, and the reason for it. We promote repeated corrections into golden cases, retrieval changes, or policy code. Clusters in the review queue then show which failure class deserves engineering work instead of asking reviewers to fix the same symptom indefinitely.

The hidden infrastructure is resumability. If a workflow pauses for approval, it has to resume from the same state after minutes, hours, or a browser refresh. That means the approval is not a chat message. It is persisted state with an audit trail: what action was proposed, who changed it, what the system did after the decision, and which future cases should learn from the correction.

**A review queue becomes useful only after correction**

1. **Route** Send only uncertain, high-stakes, or sampled cases to review. _Attention is budget._
2. **Correct** Capture the reviewer change as structured data, not just a saved final answer. _The diff is the lesson._
3. **Cluster** Group corrections by failure mode: missing context, bad threshold, tool error, policy gap. _One correction is a case; ten are roadmap._
4. **Promote** Turn repeated corrections into eval cases, retrieval fixes, policy code, or product changes. _The loop actually loops._

**The correction is the data product**

**Original output:** what the system proposed, with confidence, source pointers, and the route that sent it to review.

**Human correction:** the exact field, sentence, tool call, or decision the reviewer changed.

**Failure class:** missing context, bad retrieval, policy gap, weak extraction, tool error, or genuinely ambiguous input.

**Promotion path:** eval case, alias dictionary, prompt change, product rule, or "do not automate this yet."

_Saving only the approved final answer throws away the part that teaches the system._

**What this post is in conversation with**

- [Production-grade HITL with LangGraph](https://www.reddit.com/r/LangChain/comments/1pys6wv/implementing_productiongrade_humanintheloop_hitl/): Practitioners discuss storing approval state outside the prompt so a workflow can pause and resume safely.
- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts): Official docs for the pattern this post relies on: pause execution, persist state, wait for outside input, then resume.
- [OpenAI Agents SDK human-in-the-loop](https://openai.github.io/openai-agents-js/guides/human-in-the-loop/): Demonstrates an approval-based run that pauses on a tool call and resumes from saved state.
- [The Agent Loop](https://getglad.me/writing/the-agent-loop/): Connects approval layers with trajectory tests and trace-based debugging for agent runs.
- [AI Human in the Loop](https://redis.io/blog/ai-human-in-the-loop/): Catalogues four production patterns: approval gates, confidence escalation, structured review queues, and feedback loops.

## Calibrating the route

Routing by confidence requires evidence that the score predicts human agreement. We begin with broad review, compare system confidence with reviewer verdicts, and widen the autonomous lane only where the measurements support it. The thresholds stay versioned and observable because model or input drift can invalidate them.

When I review a human-in-the-loop design, I look for two decisions: which cases require human judgment, and where corrections go afterward. Without explicit answers, the review queue adds latency while teaching the system nothing.
