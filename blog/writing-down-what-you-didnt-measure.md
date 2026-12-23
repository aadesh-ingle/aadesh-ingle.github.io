# Writing Down What You Didn't Measure

Date: October 11, 2025
Tags: #evals, #craft, #engineering
Canonical: https://aadesh-ingle.github.io/blog/writing-down-what-you-didnt-measure/

In every project I work on now, I keep a small file that puts each claim right next to its evidence. "Extraction accuracy around 97%" points straight to the eval run. "The bad negotiation behavior cost real money" is marked as an estimate from affected threads, because we never measured it cleanly. I started keeping the file after catching my own memory blur those two together.

Give memory six months and it will promote an estimate into a fact. A number you did on the back of an envelope in a meeting gets repeated once, then twice, and repetition launders it. By the third retelling, "roughly 40 of 50 in a quick harness we built that week" has turned into "80% reliability improvement." Nobody even set out to lie. The metadata just fell off. The claim outlived its uncertainty, and that uncertainty was the part that made it honest.

Whenever a claim is about to enter a deck, a doc, or a client conversation, I take a couple of minutes to add a line to the file. I write down the exact sentence people are likely to repeat, tag it as `measured`, `estimated`, or `believed`, point to whatever backs it up (an eval run, a query, a dashboard, a transcript set, a meeting note, or the plain absence of one), and jot down the cheapest check that would move it up one level. There's no fourth tag called "basically true." The `believed` bucket isn't shameful at all; most real operating knowledge lives there. The trouble starts when you dress it up as a measurement.

Keeping that small ledger pays off in ways I didn't expect when I started it. It's the same habit behind Michael Nygard's [architecture decision records](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions): six months later, when someone proposes building on top of "97%," anyone can audit the row without having to ask what you meant half a year ago. You know right away whether that foundation is solid or just hopeful.

It also changes what happens when someone pushes back. When a client or interviewer presses on a number and your answer is "that one's an estimate from affected threads, and here's how we got it," the conversation usually gets more trusting. People can hear the difference between calibration and confidence. Almost everyone has been burned by confidence.

And the `estimated` rows double as a ranked backlog. Look at the claims you repeat most often and know least firmly, and you're looking straight at your most urgent measurement debt.

## The demo voice

All the social pressure pushes the other direction. The demo voice, the pitch voice, and the interview voice all reward rounding up: tighter numbers, cleaner stories, every hedge sanded off. Worse, it works in the short term, which is what makes it corrosive. Every inflated claim that lands smoothly raises the baseline for the next one, until you're spending all your energy propping up a reputation that keeps demanding bigger claims.

"I don't know yet" and "we never measured that cleanly" can slow down a conversation that wants certainty. Still, marking an estimate while the evidence is still easy to find only takes a few minutes, and over time it's what makes people actually trust the numbers you did measure.
