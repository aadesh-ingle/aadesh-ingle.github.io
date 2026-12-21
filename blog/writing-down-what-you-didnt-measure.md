# Writing Down What You Didn't Measure

Date: October 11, 2025
Tags: #evals, #craft, #engineering
Canonical: https://aadesh-ingle.github.io/blog/writing-down-what-you-didnt-measure/

I keep a small file in each project with a claim beside its evidence. "Extraction accuracy around 97%" points to the eval run. "The bad negotiation behavior cost real money" is marked as an estimate from affected threads because we never measured it cleanly. I started the file after noticing how my memory treated those two statements over time.

What memory does, given six months, is promote estimates into facts. A number you back-of-enveloped in a meeting gets repeated, and repetition launders it. By the third retelling, "roughly 40 of 50 in a quick harness we built that week" has become "80% reliability improvement," and you're not even lying. You've just lost the metadata. The claim outlived its uncertainty, and uncertainty is the part that made the claim honest.

## The discipline

I record the measurement status when a claim first enters a deck, document, or client conversation, while I still remember how we obtained it.

It costs minutes. When a number enters a deck, a doc, or a client conversation, it gets a line in the file with one of three labels: measured (with a pointer to the run), estimated (with the method, however crude), or believed (the honest word for "experienced people think so"). That third category isn't shameful. Most operating knowledge lives there. The shame is only in dressing it as the first category.

**The metadata that keeps a number from drifting**

**Claim:** the exact sentence people are likely to repeat.

**Status:** measured, estimated, or believed. No fourth category called "basically true."

**Evidence pointer:** eval run, query, dashboard, transcript set, meeting note, or the absence of one.

**Upgrade path:** the cheapest measurement that would move the claim up one level.

_The row is useful only if someone can audit it without asking you what you meant six months ago._

The file helps in three recurring situations:

- **Future-you can tell which numbers are load-bearing.** When someone proposes building on top of "97%", you know instantly whether that foundation is concrete or hope.
- **Claims survive scrutiny because they arrive pre-scrutinized.** When a client or interviewer pushes on a number and the answer is "that one's an estimate from affected threads, here's how we got it," the conversation gets *more* trusting, not less. People can hear the difference between calibration and confidence. They've all been burned by confidence.
- **It tells you what to measure next.** The estimated column is a ranked backlog. The claims you repeat most often and know least firmly are, almost by definition, your most urgent measurement debt.

## Against the demo voice

The pressure runs the other way, of course. The demo voice, the pitch voice, the interview voice all reward rounding up: tighter numbers, cleaner stories, the hedge sanded off. And in the short term it works, which is what makes it corrosive. Every inflated claim that lands successfully raises the baseline for the next one. You end up maintaining a reputation instead of having one.

"I don't know yet" and "we never measured that cleanly" can slow a conversation that wants certainty. Over time, marking estimates consistently makes a measured claim easier for other people to trust and reuse.

The practice requires only a small file and the discipline to update it while the evidence is still easy to find. That is enough to stop an estimate from acquiring false precision through repetition.

**What this post is in conversation with**

- [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/): SRE service-level objectives show why a measurement needs a stable definition before a team can use it to make decisions.
- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions): Same habit in architecture form: preserve context and consequences before memory rewrites why a decision happened.
- [DORA metrics](https://dora.dev/guides/dora-metrics/): DORA provides an example of operational claims tied to explicit metric definitions and tracked consistently over time.
