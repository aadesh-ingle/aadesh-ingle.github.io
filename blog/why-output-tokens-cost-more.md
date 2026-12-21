# Why Output Tokens Cost More Than Input

Date: February 15, 2025
Tags: #llm, #infrastructure
Canonical: https://aadesh-ingle.github.io/blog/why-output-tokens-cost-more/

LLM providers commonly charge more for output tokens than input tokens. The difference follows, in part, from how serving systems process a prompt and generate a response. Understanding those two phases makes output limits, prompt caching, and streaming easier to reason about.

## One pass in, one token at a time out

When your request arrives, the prompt is processed in a single parallel pass. Every input token flows through the model together, the GPU does what GPUs love (large batched matrix work), and the per-token cost is comparatively small. This phase is called prefill.

During generation, each new token depends on the previous output tokens. Serving systems still batch requests and parallelize model computation, but they cannot generate all positions in a response in one pass. Longer outputs therefore consume repeated decode steps and hold serving resources for longer.

The model also caches attention keys and values for the tokens processed so far, and that state occupies GPU memory for the duration of a request. Long contexts affect memory occupancy as well as compute, which can reduce the number of requests a serving system handles concurrently.

## What providers do about it, and why you see the side effects

Providers use techniques such as continuous batching to interleave decode steps from many requests and keep GPUs occupied. The resulting latency still varies with queue depth, request shape, and the other work being served at the same time.

Prompt caching provides another lever. When requests share a long prefix such as a system prompt or tool schema, a provider can reuse computed state instead of repeating the entire prefill. Discounted cached-input rates expose some of that reuse to customers.

The operational catch is that caching is literal. A timestamp, request ID, randomized example order, or user-specific paragraph placed near the top can turn a reusable prefix into a miss. The system may be logically equivalent and economically different. Prompt organization is therefore not only readability. It is cache-key design.

**Prompt shape decides whether prefix caching can help**

1. **Stable prefix first** System prompt, tool schemas, output contract, and examples stay byte-for-byte stable at the top. _Cacheable._
2. **Volatile context later** Retrieved chunks, user-specific facts, timestamps, and conversation tail come after the shared prefix. _Pay full price only for what changes._
3. **Deterministic serialization** Keep object key order and schema wording stable so logically identical prompts are also textually identical. _A reordered JSON object is a cache miss._

_This is why prompt organization is infrastructure work. It changes cache hit rate, latency, and cost._

## What this should change in how you build

Practical consequences, in the order they've saved me money:

1. **Cap output length anywhere prose isn't the product.** Output is the expensive direction and the slow one. An extraction task that returns a paragraph of polite framing around the JSON is paying premium rates for filler. Asking for terseness is a cost optimization, not a style preference.
2. **Structure long prompts for cache hits.** Stable prefix first (system prompt, schemas, examples), volatile content last. A reordered prompt that breaks prefix-sharing silently turns cached rates back into full rates.
3. **Don't pad max-token limits "to be safe."** Generous ceilings invite generous answers, and some serving stacks make scheduling decisions off your declared maximum. Set limits near what correct output actually needs.
4. **Watch the verbosity of structured output.** Schema design is cost design: key names are tokens, nesting is tokens, and a chatty schema multiplies across every request you'll ever make.
5. **Stream by default for anything user-facing.** It doesn't make generation faster, but it makes the sequential wait honest, and perceived latency is the latency users act on.

**The practical knobs are not interchangeable**

| Case | Helps most with | Failure mode |
| --- | --- | --- |
| **Output cap** | Cost and end-to-end latency | Set too low and the model truncates useful work. |
| **Stable prefix** | Prefill latency and cached-input pricing | One timestamp or request ID near the top destroys reuse. |
| **Short keys** | Structured-output token count | Over-optimized schemas become unreadable to humans. |
| **Streaming** | Perceived latency | It does not reduce total decode work. |

**What this post is in conversation with**

- [Transformers caching](https://huggingface.co/docs/transformers/en/cache_explanation): The workbench simplifies autoregressive generation: prior attention keys and values are reused as the output grows. It is not a measured cost or latency model.
- [Prefix caching](https://bentoml.com/llm/inference-optimization/prefix-caching): Practical explanation of KV reuse across shared prompt prefixes and where cache hit rates come from.
- [How prompt caching works](https://sankalp.bearblog.dev/how-prompt-caching-works/): Readable walkthrough of paged attention, block hashing, and why stable prefixes matter.
- [Disaggregated prefill and decode on SageMaker HyperPod](https://aws.amazon.com/blogs/machine-learning/disaggregated-prefill-and-decode-for-llm-inference-on-sagemaker-hyperpod/): Provider-side view of the same prefill/decode split and why long prompts disturb decode latency.
- [OpenAI prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching): Official reference for cached-token accounting and why stable prompt prefixes become measurable cost signals.
- [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/pdf/2309.06180): The vLLM paper explains why KV-cache memory management is central to serving throughput, not an implementation footnote.

I spend output tokens where the generated text is itself the product. Extraction and classification paths use tighter ceilings, stable prompt prefixes, and compact schemas because verbosity there adds cost without helping the user.

## Two consequences of the mechanism

A large context window can become a memory constraint because the serving system keeps cached state for context tokens while generating the response. That state competes with other requests for GPU memory.

The declared maximum output can also affect scheduling or memory planning in some serving stacks even when a response stops early. For that reason, I set the ceiling near the longest correct answer instead of treating it as a harmless safety margin.
