# The First Two Weeks Are for Listening

Date: May 17, 2026
Tags: #craft, #production, #engineering
Canonical: https://aadesh-ingle.github.io/blog/the-first-two-weeks-are-for-listening/

Before I ask for codebase access on a new engagement, I want an hour with whoever does the work. That might be the ops person with eleven browser tabs, the coordinator who knows which customers call instead of emailing, or the reviewer who spots a bad record without being able to explain the judgment yet. I ask them to walk through yesterday, including the workaround missing from the process diagram.

Several expensive failures I have seen in client AI work started before the first line of code. A team chose a capability, found a plausible place for it, and built a system that did not remove the bottleneck. The implementation worked as designed, leaving no bug that could explain why the project changed so little.

## Set the solution aside

The first founder conversation usually arrives with a solution attached: "we want an agent for X." I set that solution aside long enough to ask about the working day.

- Where does work pile up?
- What gets dropped when things are busy?
- What does someone retype from one screen into another?
- What do your best people do that your newest people can't?

Those answers reveal where work waits, gets copied, or depends on judgment that the requirements document has flattened into a box on a diagram.

**The discovery record I want after a workflow shadow**

**Screen reality:** apps open, tabs used, sheets copied from, messages checked, and the order they actually happen in.

**Judgment moments:** places where an experienced operator sees something the system cannot infer from one field alone.

**Failure smell:** duplicate entry, stale context, retyping, waiting, unofficial spreadsheet, or "ask the senior operator because she knows."

**First build candidate:** the smallest intervention that removes the bottleneck without pretending the whole workflow is understood.

_Good discovery notes preserve the mess before everyone tidies it into a requirements doc._

**What this post is in conversation with**

- [Product discovery](https://www.atlassian.com/agile/product-management/discovery): Defines product discovery as understanding customer needs and context before deciding what to build.
- [Teaching Customer Development and the Lean Startup](https://steveblank.com/2010/04/29/teaching-customer-development-and-the-lean-startup-%E2%80%93-topological-homeomorphism/): The older version of the same discipline: get outside the building when customer needs and features are still unknown.
- [A Day in the Life of a Palantir Forward Deployed Software Engineer](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1): Describes embedded engineers translating observed workflows into software rather than collecting requirements from a distance.
- [Shadowing success team as means to product discovery](https://www.reddit.com/r/ProductManagement/comments/1l4sopo/shadowing_success_team_as_means_to_product/): A practitioner thread that captures the same instinct: awkward workflows often become visible only by watching the work happen.

## What the listening buys

Two weeks of observation can look slow to a founder paying for visible progress. It often changes the first build. The worst bottleneck may need a queue and a form, or the useful AI intervention may sit one step earlier than the task everyone complains about.

A requirements document records how the organization describes its work. A walkthrough exposes the copied spreadsheet, the unofficial approval, and the customer exception that experienced operators handle without mentioning it.

Current AI capabilities make it tempting to begin with the toolkit. For those two weeks, the domain experts know more than the engineers about why the workflow has its present shape. The engineer's job is to notice where their explanations and their actions diverge without treating either as a mistake.

Across the deployments I have shipped, weak discovery has been harder to recover from than a mediocre first implementation. Code can be replaced once the team understands the workflow. A mistaken account of the work keeps sending each revision in the wrong direction.
