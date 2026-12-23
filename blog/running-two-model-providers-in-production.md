# Running Two Model Providers in Production

Date: June 21, 2025
Tags: #llm, #infrastructure, #production
Canonical: https://aadesh-ingle.github.io/blog/running-two-model-providers-in-production/

Running two LLM providers won't give you magical zero-downtime failover. Moving real production traffic still takes prompt adjustments and a full eval run, measured in days instead of milliseconds. We still run both across our client deployments: OpenAI's GPT models and Google's Gemini through the Vertex AI SDK.

Some systems split work across providers by task. One call-analytics deployment runs end to end on Vertex, handling transcription, summarization, sentiment, and intent. Supporting both providers touches everything from how we version prompts to how we debug incidents.

## Why we run both anyway

The reasons are mostly operational. Clients show up with cloud commitments, and a GCP customer often wants workloads on Vertex. Model quality also shifts across tasks and releases; a glance at the [Vertex AI release notes](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/release-notes) is a good reminder that provider behavior and model availability never sit still for long. Having a second provider already wired in gives us a way out during sustained rate limits or multi-day latency degradation. Switching in days beats spending a quarter rebuilding from scratch.

There's a useful side effect, too. Supporting two providers forces you to spell out the application contract: what goes into the model, what structure can come back, who owns retries, and what every call leaves in the logs. That boundary keeps provider quirks contained in one place.

## Prompts don't port, evals do

Early on, I assumed we'd share one prompt per task and tweak a line or two for each provider. That fell apart quickly. Identical instructions produce different formatting, refusal edges, and tool-calling habits. One model truncates where another adds extra commentary. One answers a borderline query and the other triggers a safety refusal. We stopped fighting that and started versioning prompt variants per provider.

The eval suite is what actually transfers, because its test cases describe what the product needs regardless of which model answers. Running the same cases across OpenAI and Vertex (for example, using [Promptfoo's Vertex provider](https://www.promptfoo.dev/docs/providers/vertex/) alongside OpenAI inside shared [test cases](https://www.promptfoo.dev/docs/configuration/test-cases/)) lets us gate every provider or model swap before it hits a critical path.

I read individual traces before looking at the aggregate score. Regressions usually show up in a single mangled tool argument, a soft refusal, markdown leaking into JSON, or a spike in retry costs long before they drag down the overall average. A higher headline score doesn't excuse broken tool calls or silent enum drift on a downstream workflow that expects strict JSON.

If I were starting a multi-provider setup from scratch, I'd build the eval suite and trace logging before writing a single line of routing code.

## Keep the adapter small and boring

Our provider adapter is a quarantine layer. It normalizes requests, responses, and errors, and stops there. Heavyweight universal LLM-router frameworks try to smooth away every difference between providers, which usually leaves you with a lowest-common-denominator interface and one more opaque layer to debug. A thin shim plus per-provider prompt files means a little duplication, and it's a trade I'll make every time.

Once an abstraction starts owning prompting, routing policy, eval logic, and fallback behavior, nobody can tell whether a regression came from the model, the prompt, the router, or the wrapper. Thin shims look less clever in a design doc. They're much easier to trace at 2 a.m.

Here's roughly where we draw the line on what the adapter hides and what it keeps intact:

| Layer | Normalize | Preserve |
| --- | --- | --- |
| **Request** | Input messages, tool schema shape, timeout, max output, trace metadata | Provider-specific controls that materially change quality or cost |
| **Response** | Final text, structured payload, tool calls, token usage, latency segments | Raw tool-call payload, finish reasons, safety/refusal signals, model version |
| **Error** | Retryable vs. terminal, quota vs. validation, timeout vs. provider failure | Original error class and provider request ID |
| **Prompt** | Product contract and eval assertions | Provider-specific wording when tests prove it's needed |

On every call, we also log a full provenance receipt. We record what served it (provider, region, model name and version when exposed, SDK version, and fallback path) alongside the versions of the prompt, tool schema, retrieval index, and output contract. We also keep the run's cost and shape (token counts including cached tokens, segmented latencies, retries, and finish reason) tied to the internal trace ID, provider request ID, tenant, workflow, and eval case name if it came from a gate. The first time output quality drifts and you can't answer "what changed?", you'll be glad that's there. Drift debugging without provenance is astrology.

One caveat on scope: everything here reflects calling models through APIs and SDKs. We haven't tried to make fine-tuning pipelines or provider-managed vector stores portable across clouds. At the API layer, prompts and adapters still need hands-on maintenance whenever a model changes, while the eval cases, contracts, and traces carry over.
