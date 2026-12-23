# Principles I Reread Before Starting Anything New

Date: August 18, 2024
Tags: #craft
Canonical: https://aadesh-ingle.github.io/blog/principles-i-reread-before-starting-anything-new/

I keep a short note pinned in my notes app and reread it before taking on a new project, a new client, or any serious commitment. Atul Gawande wrote an entire book ([The Checklist Manifesto](https://atulgawande.com/book/the-checklist-manifesto/)) on why experienced people still rely on short written checks once work gets messy. Mine is less formal than a surgical checklist. Every item is just a mistake I've already paid for once and would rather avoid paying for twice.

### 1. Check the problem before opening an editor

A few projects I genuinely regret shipped the exact feature someone asked for and barely moved the actual workflow. Now I treat the first problem statement like a rough guess. Before accepting it as a spec, I want to sit down and watch how the work actually happens.

### 2. Run a test before you win the argument

Earlier this year I was completely sure about an architecture, a colleague was just as sure about the opposite one, and we did what smart engineers love to do: we argued. A whole week of debate got us nowhere. Fifty test cases gave us an answer in two days. Since then I've stopped treating my own certainty as real evidence. Certainty is just a strong feeling. Whenever two good people disagree for more than a day, another meeting rarely settles it. A small test usually does.

### 3. Be willing to delete your own code

I've thrown away months of my own work once evidence showed the first design was wrong. It feels awful in the moment, almost wasteful. Every time I've fought to defend a bad implementation anyway, keeping it alive ended up costing far more than starting over.

### 4. Build things that stay quiet in production

I still have a soft spot for clever designs, and almost every clever design I've ever built wanted constant babysitting. The better system is usually the duller one: it handles the failure modes we already know about, and the client's own team can run it without calling me.

### 5. Say out loud what you didn't measure

This is the habit I have to force myself to keep. Saying "we estimated that number from a handful of cases" or "this worked in our setup, and I haven't tested yours yet" always feels like I'm poking holes in my own pitch. In practice, it's what makes people trust everything else I say. You either build a reputation that compounds on its own or you spend all your energy propping one up.

### 6. Put it on a schedule

Before my Master's, I spent close to four years teaching at shelter homes on Saturdays. Nothing about any single Saturday was memorable on its own, which was kind of the whole point. The real value only showed up because it accumulated, and it only accumulated because the calendar didn't ask whether I felt motivated that morning. Most durable things I've built since (skills, trust, writing on this blog) have worked the exact same way. Inspiration makes for a nice afternoon; it's a terrible thing to depend on.

Looking back over the list, none of these mention a language, a model, or a framework. That probably tracks. The stack changes on every project; these are the mistakes that keep following me from one to the next.
