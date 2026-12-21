# Demos Close Deals. Boring Systems Keep Them.

Date: September 13, 2025
Tags: #production, #engineering, #craft
Canonical: https://aadesh-ingle.github.io/blog/demos-close-deals-boring-systems-keep-them/

About ninety days after an AI contract is signed, the conversation changes. The client stops discussing the successful demo and starts asking why Tuesday's batch failed, what the system costs per month, and what happens when an input looks like *this*.

A demo runs on selected input in a meeting with the builders present. Production receives whatever the workflow produces, including malformed input and provider failures, while the builders are elsewhere. In the deployments we have shipped, the model's average quality has rarely explained the support burden by itself.

## The unglamorous list

What actually gets judged after day ninety:

- Does it degrade gracefully when an upstream provider hiccups, or does it take the client's workflow down with it?
- When it's wrong (and on a long enough timeline it is always sometimes wrong), does anyone find out before the customer does?
- Can the client's own team understand what it did and why, or does every anomaly become a support ticket to us?
- Is the cost curve flat as volume grows, or does success itself become the budget problem?

These questions rarely appear in the sales demo. They determine how much attention the system requires after launch and whether the client can operate it without us.

**What I want in place before the client stops watching the demo**

**Owner:** named person or team for workflow errors, model regressions, provider incidents, and cost anomalies.

**Signals:** eval pass rate, exception queue size, latency p95, cost per workflow, failed tool calls, and unresolved customer-visible errors.

**Fallbacks:** manual lane, retry policy, degraded mode, provider switch criteria, and the message users see when automation pauses.

**Client handoff:** where they inspect a run, correct an exception, export evidence, and decide whether engineering needs to be called.

_The point is not ceremony. It is making support boring before volume makes support expensive._

**What this post is in conversation with**

- [The Principles of Production AI](https://www.inngest.com/blog/principles-of-production-ai): Describes the eval, guardrail, orchestration, and observability work required to move an AI system past a pilot.
- [Datadog LLM guardrails best practices](https://www.datadoghq.com/blog/llm-guardrails-best-practices/): Covers runtime validation, sensitive-data handling, tool misuse, and monitoring the guardrails themselves.
- [Implementing SLOs](https://sre.google/workbook/implementing-slos/): The SRE framing is useful here: production trust comes from explicit service targets and agreed policies, not reassuring language.

## The trap

At signing time, two vendors can produce similar demonstrations while only one has retries, idempotency, observability, fallbacks, and an eval suite. The difference may remain invisible until volume grows or a provider has a bad day. Building that operational layer before the client can see its value requires judgment about the failures likely to arrive later.

I use "boring" for a system whose common failures already have owners, signals, and recovery paths. The client's ops team can inspect an anomaly and correct it without turning each one into an engineering incident. Reaching that point takes work that the original demo does not show.

A strong demo still matters because the model can do work worth showing. After the contract, the client lives with the runbook, exception queue, and monthly bill. Those are also what an existing customer will discuss when a prospect asks them for a reference.
