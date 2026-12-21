# Running Two Model Providers in Production

Date: June 21, 2025
Tags: #llm, #infrastructure, #production
Canonical: https://aadesh-ingle.github.io/blog/running-two-model-providers-in-production/

Across the client systems we run, two model providers are live in production: OpenAI's GPT series and Google's Gemini through the Vertex AI SDK. One call-analytics deployment handles transcription, summarization, sentiment, and intent on Vertex end to end; other systems mix providers by task. Supporting both affects prompts, evaluation, tracing, and incident response.

## Why bother

The reasons are mostly operational.

Clients arrive with cloud commitments, and a GCP customer may require Vertex. Models also perform differently by task, with that difference changing between releases. A second provider gives us a migration path during sustained rate limits or degraded latency, although moving traffic still takes evaluation and prompt work. In practice, the advantage is movement measured in days instead of quarters, not instant failover.

Running two providers also forces the team to define an application contract: what the model receives, what it may return, which side owns retries, and what evidence each run leaves behind. That contract keeps provider-specific behavior at a boundary the team can inspect.

## The myth of the portable prompt

I expected to reuse prompts with small provider-specific adjustments. In practice, the same instructions produce different formatting, refusal, and tool-calling behavior. One model may truncate where another embellishes; another may comply where the first refuses. We therefore version prompt variants by provider rather than treating the prompt as portable application code.

The eval suite transfers because its cases describe the product contract rather than a provider's behavior. We run the full suite before a provider or model change reaches a critical path. Aggregate improvements do not waive regressions on rate limits, tool arguments, or refusal behavior that matter to a particular workflow.

I would design the evaluation and tracing harness before the router. The provider adapter should record which model served a request, which prompt and tool contract it saw, what it tried to do, and how the result compared with the same case on the other path.

## Two smaller lessons

**Keep the abstraction layer thin.** We normalize requests, responses, and errors, and stop there. The heavyweight do-everything LLM-router frameworks average away each provider's strengths to give you a lowest-common-denominator interface. A thin shim plus per-provider prompt variants kept the strengths and cost us a little duplication, which is the right trade.

**Log which provider and model version served every single request.** The first time quality drifts and you can't answer "what changed?", you'll wish you had. Drift debugging without provenance is astrology.

**The receipt every model output should carry**

**Served by:** provider, region, model name, model version if exposed, SDK version, and fallback path.

**Prompt state:** prompt version, tool schema version, retrieval index version, and output contract version.

**Run shape:** input tokens, output tokens, cached tokens if available, latency segments, retry count, and finish reason.

**Debug handle:** provider request ID, internal trace ID, tenant, workflow, and the eval case name if the run came from a gate.

_A provider abstraction is only useful if it preserves the details you need during drift._

**What the abstraction should and should not hide**

| Case | Normalize | Preserve |
| --- | --- | --- |
| **Request** | Input text/messages, tool schema shape, timeout, max output, tracing metadata. | Provider-specific controls that materially change quality or cost. |
| **Response** | Final text, structured payload, tool calls, token usage, latency segments. | Finish reasons, safety/refusal signals, model-version details. |
| **Error** | Retryable vs terminal, quota vs validation, timeout vs provider failure. | Original error class and provider request ID. |
| **Prompt** | The product contract and eval expectations. | Provider-specific wording when behavior proves it is necessary. |

## The adapter is a quarantine layer

The adapter contains provider differences at one explicit boundary.

That means I want provider-specific code to be explicit and small: auth, endpoint shape, request construction, response parsing, retry classification, and usage accounting. Prompt variants live beside the provider, not buried inside a universal prompt builder. Tool-call parsing keeps the raw provider payload, even if the application gets a normalized object. Errors are normalized enough for operations, but the original error is still logged because "retryable provider error" is not enough when the provider changes behavior.

The mistake is building the abstraction too high. Once the adapter owns prompting, routing policy, eval interpretation, and fallback behavior, nobody can tell whether a regression came from the model, the prompt, the router, or the abstraction itself. Thin shims are less elegant. They are also easier to debug at 2 a.m.

**What to diff before moving traffic**

| Case | Signal to inspect | Why it matters |
| --- | --- | --- |
| **Tool calls** | Names, arguments, missing calls, extra calls, and finish reasons. | The user sees a wrong side effect, not a "model behavior difference." |
| **Refusals** | Safety blocks, soft refusals, and over-compliance on risky requests. | One provider may refuse where another tries to be helpful. |
| **Shape** | JSON validity, required fields, enum drift, markdown leakage. | Most downstream systems are less forgiving than a chat UI. |
| **Economics** | Input tokens, output tokens, cached tokens, retries, latency segments. | A better answer that doubles retry cost may still be a bad route. |

_Aggregate score is the last line I read. The regression usually appears in a trace before it appears in the average._

**What this post is in conversation with**

- [Promptfoo test case configuration](https://www.promptfoo.dev/docs/configuration/test-cases/): Primary documentation for cases with inputs and assertions. The diagram uses invented outputs to illustrate a shared gate, not measured provider behavior.
- [Vertex AI release notes](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/release-notes): A reminder that provider behavior and model availability are moving targets, not static dependencies.
- [Promptfoo Vertex AI provider](https://www.promptfoo.dev/docs/providers/vertex/): Documents how Promptfoo configures Vertex models inside the same test cases used for other providers.
- [OpenAI function calling guide](https://developers.openai.com/api/docs/guides/function-calling): Defines the application-side sequence: receive a tool call, execute code, return the tool output, and continue the model turn.

Our experience covers model access through APIs and SDKs, not each provider's fine-tuning stack or vector platform. At that layer, the durable work is the harness: eval cases, logging, and application contracts. We can reuse those when a provider changes even though the prompts and adapters still need attention.
