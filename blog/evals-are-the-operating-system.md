# Evals Are the Operating System

Date: April 12, 2026
Tags: #evals, #llm, #production
Canonical: https://aadesh-ingle.github.io/blog/evals-are-the-operating-system/

One of our customers runs a freight platform where an AI agent negotiates loads with brokers over email. When a negotiation goes sideways, it hits margin and strains a broker relationship long before anyone on our team opens the thread.

Early on, we checked changes by sampling threads by hand. That broke once traffic grew past what a few engineers could actually read. Somewhere along the way, the agent got too eager to close and started agreeing to terms it should've rejected. We caught it late by digging through affected threads. We estimated the dollar cost from those conversations afterward, though we never had a clean before-and-after number.

Then a model migration forced the issue. We needed to move from GPT-4o to GPT-4.1, and benchmark charts couldn't tell us if the new model would hold our rate bounds, call the right tools, or keep the right negotiation posture. Reading ten thousand email threads by hand before cutover was out of the question.

## Splitting code from judgment

I pushed to build an eval suite before touching production. It slowed down roadmap work, and I felt that pressure, but without it we had no repeatable way to compare the two models on threads that actually cost money.

We ended up with 87 test functions and 19 golden cases pulled from real broker negotiations. The design choice I'd still defend first is where we drew the line between code and a model judge (a split [Ruchit Suthar lays out well](https://ruchitsuthar.com/blog/software-architecture/llm-evals-building-the-regression-net/)).

Anything with a right answer got a deterministic assertion. Rate boundaries, compliance checks, load IDs, malformed tool arguments, things the agent must never offer: plain code checks all of those. No LLM gets a vote.

We used an LLM judge strictly for tone. Does the reply sound professional? Does it read like an experienced negotiator talking to a broker? Before trusting that judge, we checked its scores against human ratings on the same samples. If a judge can't agree with the people who know the business, it stays out of the release gate.

Plenty of teams let an LLM judge grade everything, including checks that have exact answers. You end up with a noisy suite nobody trusts, and a flaky suite is dangerous because people either ignore real failures or take false comfort from green runs.

Even a tone-only judge drifts over time, so we treat it like a measuring instrument that needs calibration. We collect human corrections, fold the sharpest disagreements back in as examples, and track agreement over time (similar to [the calibration loop LangChain documents](https://www.langchain.com/resources/llm-as-a-judge)). A judge prompt that sounds sensible in a PR review stays uncalibrated until you test it on the borderline threads your team actually argues over.

## Moving money out of the prompt

Writing the evals uncovered a bigger structural bug. Part of our negotiation policy lived inside the prompt, which meant the model had discretion over numbers. Around money, discretion is the last thing you want.

We pulled the negotiation rules (what can be offered, when, and inside what bounds) out of the prompt and into server-side code. The model drafts the email; deterministic code approves or blocks the rate. Once we moved that boundary, an entire category of pricing mistakes disappeared. Prompts drift when you swap models, while an `if` statement stays put.

```python
# The model never decides the rate. Policy does.
def validate_offer(offer: Offer, load: Load) -> Verdict:
    if offer.rate < load.floor_rate:
        return Verdict.reject("below floor")
    if offer.rate > load.ceiling_rate:
        return Verdict.reject("above ceiling")
    return Verdict.allow()
```

That snippet is illustrative rather than our actual production code, just to show the boundary. One of our 19 golden cases exercises this exact split: a redacted broker thread (with its original trace IDs and expected tool calls intact) where a counteroffer sounds completely reasonable in plain English, but slips below the load's rate floor. The assertions verify that the rate validator rejects the offer, that no tool call commits the bad rate or scrambles the load ID, and that the drafted reply gives a polite refusal or escalation path without inventing a number. That thread shape reached production once, so the case stays in the suite across every prompt and model change.

## What held up in production

When we ran the GPT-4o to GPT-4.1 cutover through the suite, it caught two real regressions that would've gone straight to brokers. We fixed both before flipping traffic, and customers never saw either bug.

Today the system handles 80,000+ emails and 10,000+ loads across five production tenants, and nobody has to spend their afternoons scrolling through broker threads hoping to spot a drift in behavior. Model swaps, prompt edits, and policy changes all run through the same 87 checks before they ship.

To keep my own accounting honest, here's what we actually measured versus what we estimated after the fact:

| Claim | Status | Evidence |
| --- | --- | --- |
| 87 test functions | Measured | Counted in the eval suite used as the migration gate. |
| 19 golden cases | Measured | Pulled from real negotiation threads and kept as named regression cases. |
| Dollar impact of the eager-closing behavior | Estimated | Estimated from affected conversations afterward; we never had a clean before/after baseline. |
| 80,000+ emails and 10,000+ loads | Measured | Production-volume counters across the five tenants this system serves. |

The estimated row is the one that still bugs me. Everything else on that list is counted by code, and keeping the suite in CI is how we make sure the next regression gets caught before a broker ever sees it.
