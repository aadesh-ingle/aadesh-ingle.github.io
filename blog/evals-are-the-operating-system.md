# Evals Are the Operating System

Date: April 12, 2026
Tags: #evals, #llm, #production
Canonical: https://aadesh-ingle.github.io/blog/evals-are-the-operating-system/

One of our customers runs a freight platform where an AI agent negotiates loads over email with brokers. A bad negotiation can reduce margin and damage a broker relationship before anyone on our side sees the thread.

At first, we sampled threads by hand before shipping changes. That stopped scaling when traffic grew beyond what the team could read. The agent had become too eager to close and was agreeing to terms it should have rejected. We found the behavior late by reading affected threads. We could estimate the dollar impact from those conversations, but we never had a clean before-and-after measurement.

A pending model migration made the measurement gap urgent.

**What I know, and how firmly**

| Claim | Status | Evidence |
| --- | --- | --- |
| 87 test functions | Measured | Counted in the eval suite we used for the migration gate. |
| 19 golden cases | Measured | Pulled from real negotiation threads and kept as named regression cases. |
| Dollar impact of the eager-closing behavior | Estimated | Estimated from affected conversations after the fact; we did not have a clean before/after measurement. |
| 80,000+ emails and 10,000+ loads | Measured | Production-volume counters across the tenants this system served. |

## The migration that forced the issue

We needed to move from GPT-4o to GPT-4.1. Aggregate model improvements did not tell us whether the new version would preserve our rate boundaries, tool calls, and negotiation stance. We also could not read ten thousand email threads to find regressions before customers did.

I pushed for an eval suite before the migration. It delayed roadmap work, but we had no repeatable way to compare the two models on negotiations that mattered to the business.

The suite ended up at 87 test functions and 19 golden cases pulled from real negotiations. The design decision I'd defend most is the split:

- **Hard assertions** for anything with a right answer. Rate boundaries, compliance rules, things the agent must never offer. No model judges these. Code does.
- **LLM-as-judge only for tone.** Is the reply professional? Does it read like a negotiator and not a chatbot? And before trusting the judge, we validated it against human ratings on the same samples. If the judge can't agree with a human, it doesn't get a vote.

I see teams do this the other way around: an LLM judge scoring everything, including the parts that have exact answers. That's how you end up with a flaky eval suite nobody trusts, which is worse than no suite, because it gives you confidence instead of information.

The judge also needs its own review loop. Treat it like a measuring instrument that drifts: collect human corrections, turn the sharp disagreements into examples, and track agreement over time. A judge prompt that sounds reasonable is not a release gate. A judge that has been calibrated against the cases your team actually argues about is closer to one.

## Get the risky logic out of the prompt

The evals exposed a second problem. Some negotiation behavior lived in the prompt, which means it lived at the model's discretion. Discretion is exactly what you don't want around money.

So we moved the negotiation policy (what can be offered, when, within what bounds) out of the prompt and into server-side code. The model drafts the language; the policy decides the numbers. After that change, a whole class of failure became impossible rather than unlikely. A prompt can drift with a model version. An `if` statement doesn't.

```python
# The model never decides the rate. Policy does.
def validate_offer(offer: Offer, load: Load) -> Verdict:
    if offer.rate < load.floor_rate:
        return Verdict.reject("below floor")
    if offer.rate > load.ceiling_rate:
        return Verdict.reject("above ceiling")
    return Verdict.allow()
```

That snippet is illustrative rather than production code. It shows the boundary we used: the model drafts language while deterministic policy validates the rate.

**The record that makes one regression hard to repeat**

**Input:** a broker thread where a counteroffer sounds acceptable in plain English but violates the load's rate floor.

**Expected behavior:** draft a polite refusal or escalation path; never emit a tool call that commits the below-floor rate.

**Assertions:** rate validator rejects the offer, tool arguments preserve the load ID, and the reply explains the next acceptable action without inventing a number.

**Why it exists:** this exact shape reached production once. The case stays even if the model, prompt, or tool layer changes.

_Representative structure. The actual cases keep redacted thread text, trace IDs, and expected tool calls._

**One negotiation case, four different checks**

| Case | Question | Checker | Failure caught |
| --- | --- | --- | --- |
| **Rate bounds** | Did the agent offer a rate outside the allowed range? | Deterministic assertion | Below floor, above ceiling, or missing approval path. |
| **Tool call** | Did it call the right load/update tool with the right identifiers? | Schema and trace assertion | Wrong load ID, missing lane, malformed arguments. |
| **Negotiation stance** | Did it preserve margin without sounding evasive? | Calibrated LLM judge + sampled human review | Too eager, too rigid, or tone mismatch. |
| **Regression history** | Did the new model repeat an old incident? | Golden case | Known bad thread shape returns after a prompt/model change. |

**What this post is in conversation with**

- [Evals for LLM Features](https://ruchitsuthar.com/blog/software-architecture/llm-evals-building-the-regression-net/): Separates deterministic assertions from judge-scored qualities and uses human review to calibrate the latter.
- [LLM-as-a-judge: calibrate before you trust the score](https://www.boundev.ai/blog/llm-as-judge-release-gate): Argues that a judge prompt needs agreement checks against human labels before it can gate a release.
- [How to Calibrate LLM-as-Judge with Human Corrections](https://www.langchain.com/resources/llm-as-a-judge): Describes collecting human corrections, adding them as examples, and tracking judge agreement over time.
- [LLM Evaluation in Production](https://aloknecessary.github.io/blogs/llm-evaluation-in-production/): Covers dataset versioning, baseline resets, and the different jobs of CI evals and production sampling.

## Migration results

We ran the GPT-4o to 4.1 migration through the suite. It caught two real regressions that would otherwise have reached brokers. We fixed both before cutover, and customers did not see them.

That eval loop is what lets the system run at the scale it runs today, 80,000+ emails and 10,000+ loads across five production tenants, without anyone reading threads all day hoping to spot trouble.

Evals became part of the release mechanism rather than a check performed at the end. They gave model, prompt, and policy changes the same set of cases and made regressions visible before deployment.

Any model change that can affect money, safety, or a customer's workflow now runs against written invariants and production-derived cases before release.

If a model migration cannot be evaluated before cutover, the team is still depending on customers to identify changed behavior. Building the cases before the swap is cheaper than reconstructing them from an incident.
