# The First Two Weeks Are for Listening

Date: May 17, 2026
Tags: #craft, #production, #engineering
Canonical: https://aadesh-ingle.github.io/blog/the-first-two-weeks-are-for-listening/

Before I ask for repo access on a new client engagement, I ask for an hour with whoever actually does the work. Maybe that's the ops person living inside eleven browser tabs, the coordinator who knows which customers call instead of emailing, or the reviewer who spots a bad record without being able to explain the judgment yet. I ask them to walk me through yesterday, especially the workaround that never made it onto the process diagram.

Several expensive failures I've seen in client AI projects started before anyone wrote a line of code. A team picked a capability, found a plausible spot to plug it in, and shipped something that worked exactly as designed while leaving the real bottleneck untouched. There was no bug to debug, because the code did what it was told. It just solved the wrong thing.

The first call with a founder almost always arrives with a solution already picked out: "we want an agent for X." I try to park that idea for a little while and ask about the actual day:

- Where does work pile up?
- What gets dropped when things get busy?
- What is someone retyping from one screen into another?
- What do your best people do that your newest people can't?

Those answers point straight at where work waits around, gets copied by hand, or leans on judgment that a neat requirements doc flattened into a box on a diagram.

## What shows up on the screen

A requirements document records how an organization describes its work. A walkthrough shows you the actual order of things: which apps stay open, which unofficial spreadsheet everyone copies from, which messages get checked before an approval goes through. It's the same instinct behind [Palantir's forward deployed engineers](https://blog.palantir.com/a-day-in-the-life-of-a-palantir-forward-deployed-software-engineer-45ef2de257b1) sitting beside operators instead of taking tickets from a distance.

In my shadowing notes, I try to preserve that mess before anyone tidies it into a spec. I'm watching for the judgment calls where an experienced operator catches something no single field in the database would ever reveal. I'm looking for duplicate entry, stale context, waiting, and any step whose real rule is "ask the senior operator because she knows." Once those patterns show up, the first build usually gets much smaller. You want the smallest change that clears the bottleneck without pretending you already understand the whole workflow.

## When listening feels slow

Two weeks of watching and asking questions can make a founder nervous when they're paying for visible progress. I get why. Nobody loves watching two weeks pass with little to demo. Still, those two weeks change the first build more often than not. Sometimes the worst bottleneck just needs a queue and a clean form. Other times the useful AI step sits one stage earlier than the task everyone has been complaining about.

Current AI tools make it tempting to start with the tools. For those first two weeks, the domain experts know far more than the engineers about why the workflow ended up shaped the way it is. My job in those rooms is noticing where what people say they do and what they actually do drift apart, without treating either side like a mistake.

Across the deployments I've shipped, skipping the listening has always been harder to recover from than a mediocre first build. Messy code is easy to replace once you understand the work. A wrong account of the workflow keeps sending every revision in the wrong direction.
