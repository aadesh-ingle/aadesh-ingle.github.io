# Where the Human Belongs in the Loop

Date: November 8, 2025
Tags: #agents, #production, #craft
Canonical: https://aadesh-ingle.github.io/blog/where-the-human-belongs-in-the-loop/

"Human in the loop" shows up in almost every architecture doc the second an AI workflow starts looking risky. We put human review into several pipelines ourselves, and the first thing you learn in production is that slapping a reviewer onto a workflow says nothing about whether quality or safety actually improved.

The default design is the worst one: send every single output to a review queue. Pretty quickly your throughput is capped by how fast a person can click, and anyone staring at a long stream of mostly-correct outputs slips into approving on autopilot. You end up paying for both automation and manual labor while nobody tracks how often the reviewer actually caught a mistake.

Reviewer attention is a scarce budget, so we route accordingly. High-confidence, reversible actions go straight through without blocking on a person. Uncertain outputs and irreversible actions pause for human review. We still pull a steady random sample from the autonomous lane, because without sampling you have no way of noticing when your confidence thresholds go stale.

## What gets thrown away at approval

A lot of review UIs overwrite the model's draft with whatever the reviewer typed and call it done. Saving only the final approved value throws away the exact signal that makes the system better.

Every time a person edits an output, we want the diff stored as structured data: what the model originally proposed (along with its confidence score, source pointers, and why it got routed to review), the exact field, sentence, tool call, or decision the reviewer changed, and a tag for the failure class. Was it missing context, bad retrieval, weak extraction, a tool error, a policy gap, or genuinely ambiguous input?

One correction fixes a single run. Ten corrections in the same cluster tell you what to work on next sprint. That cluster becomes a golden eval case, an alias dictionary entry, a retrieval fix, a piece of policy code, or a clear decision to stop trying to automate that slice for now. Otherwise you're asking reviewers to fix the same symptom over and over indefinitely.

## Pausing cleanly and tuning the threshold

The unglamorous plumbing underneath all of this is resumability. When a workflow stops for approval, a human might come back minutes later, hours later, or after refreshing the browser tab completely. You have to persist the execution state and an audit trail (what was proposed, who edited it, and what ran after the decision) so the run can wake back up cleanly. That's the exact problem tools like [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) and the [OpenAI Agents SDK human-in-the-loop flow](https://openai.github.io/openai-agents-js/guides/human-in-the-loop/) are built around.

Routing by confidence also has to prove itself against real reviewers. You can't trust a confidence score until you've checked it against real people. We start with broad human review, compare the system's confidence against reviewer verdicts, and widen the autonomous lane only where the measurements hold up. Those thresholds stay versioned and monitored, because model updates or shifts in customer data can break calibration fast.

If you run a review queue today, pull your numbers and check how often reviewers actually change an output. If that rate is near zero, you're burning human attention on work that didn't need a gate. If it stays high month after month without dropping, your corrections are disappearing into a void.
