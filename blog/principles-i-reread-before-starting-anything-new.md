# Principles I Reread Before Starting Anything New

Date: August 18, 2024
Tags: #craft
Canonical: https://aadesh-ingle.github.io/blog/principles-i-reread-before-starting-anything-new/

I keep a short list in my notes app and reread it before a new project, client, or commitment. Each item records a mistake I would rather not pay for again.

**Solve the right problem before writing a single line of code.** Several projects I regret delivered the requested feature without improving the workflow. I now treat the initial problem statement as a hypothesis and ask to see the work before accepting it as a specification.

**Decide with evidence, not opinions.** Earlier this year I was sure about an architecture, and a colleague was sure about the opposite, and we did the thing teams do: we argued. The argument produced nothing for a week. Fifty test cases produced an answer in two days. I've stopped trusting my certainty as an input; it's a feeling, not a measurement. When two smart people disagree for more than a day, the cheapest path forward is almost never more discussion. It's a test.

**Be comfortable deleting your own work.** I have deleted months of work after evidence showed that the first design was wrong. Defending the implementation would have cost more than replacing it, even when the replacement felt wasteful at first.

**Prefer work that stays quiet in production.** I have a weakness for elegant designs that demand continuing attention. A system that handles its known failures and can be operated by the client's team is usually the better result.

**Say what you didn't measure.** The habit I'm most deliberate about: stating the boundary of what I actually know. "That number is an estimate, not a measurement." "This worked in our setting; I haven't tested yours." It feels like weakening your case. In practice it's the only thing that makes the rest of your case believable, and it's the difference between a reputation that compounds and one that needs constant maintenance.

**Show up on a schedule, not on inspiration.** Before my Master's, I spent close to four years teaching at shelter homes on Saturdays. Nothing about any single Saturday was remarkable, and that was the entire point: the value was in the accumulation, which only existed because the schedule didn't negotiate with my mood. Everything durable I've built since, skills, trust, this writing habit, has worked the same way. Inspiration is a lovely visitor and a terrible employer.

**What this post is in conversation with**

- [The Checklist Manifesto](https://atulgawande.com/book/the-checklist-manifesto/): Gawande shows why experienced people still use short written checks when the work becomes too complex to hold in memory.
- [Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions): Nygard's decision-record format preserves context and consequences while the reasons for a choice are still available.
- [DORA metrics](https://dora.dev/guides/dora-metrics/): A software-delivery example of deciding with measured signals rather than team confidence.

I notice, rereading the list, that none of these are about technology. That tracks. The technical decisions change with every project; these are the ones that follow me from project to project, which is how I know they're mine.
