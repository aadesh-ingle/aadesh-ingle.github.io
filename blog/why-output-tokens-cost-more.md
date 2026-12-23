# Why Output Tokens Cost More Than Input

Date: February 15, 2025
Tags: #llm, #infrastructure
Canonical: https://aadesh-ingle.github.io/blog/why-output-tokens-cost-more/

Open almost any LLM pricing page and output tokens cost several times as much as input tokens. A big reason for that gap is what the hardware has to do when reading your prompt versus writing a reply, and keeping the two phases in mind saves real money once you start tuning prompts and limits.

## One parallel pass in, one token at a time out

When a request hits the serving stack, the prompt goes through in a single parallel pass called prefill. Every input token flows through the model together, giving the GPU the large batched matrix math it was built for. Per-token compute cost stays relatively low.

Generation works differently. Because each new token depends on all the tokens generated before it, the serving system steps through decode one token position at a time. Providers still batch multiple users' requests and parallelize math inside each step, yet longer answers force more sequential passes and keep the request alive on the cluster for longer.

Memory tightens alongside compute. As tokens are processed, the model caches attention keys and values (the KV cache) in GPU memory so it doesn't recompute earlier context on every decode step. That memory stays pinned until the response finishes. As the [vLLM PagedAttention paper](https://arxiv.org/pdf/2309.06180) details, KV-cache footprint directly limits how many concurrent requests a GPU can serve at once. Long contexts and long replies compete directly for memory capacity.

## Batching, prefix caching, and the side effects you feel

Serving stacks work hard to hide these bottlenecks. Continuous batching interleaves decode steps from many active requests to keep GPUs busy, while architectures like [disaggregated prefill and decode](https://aws.amazon.com/blogs/machine-learning/disaggregated-prefill-and-decode-for-llm-inference-on-sagemaker-hyperpod/) try to keep long prompts from stalling ongoing token generation. Even with those optimizations, your latency still moves with queue depth, request shape, and whatever else is sharing the cluster.

Prompt caching attacks the prefill side. When a stream of requests shares a long prefix (a system prompt, tool definitions, few-shot examples), the provider can reuse already-computed KV state instead of running prefill again. Discounted cached-input pricing passes part of that savings back to you (see [OpenAI's prompt caching docs](https://developers.openai.com/api/docs/guides/prompt-caching) and [this walkthrough of how prefix hashing works](https://sankalp.bearblog.dev/how-prompt-caching-works/)).

The catch is that prefix caching is completely literal. Stick a timestamp, a request ID, a user-specific paragraph, or randomized few-shot examples near the top of your prompt, and you've turned a cache hit into a full-price miss. Even reordered keys in a serialized JSON schema can break prefix reuse. Two prompts can mean the exact same thing to the model and cost very different amounts to run.

## What actually saves money

In practice, these mechanics changed how we build, roughly in the order they've saved us money:

1. **Cap output anywhere prose isn't the product.** Output is the slow, expensive direction. An extraction call that wraps JSON in a polite paragraph of framing pays premium token rates for filler. Asking for terse replies and setting a tight ceiling directly cuts cost and latency, though setting the cap too low will truncate real work, so test the boundary.
2. **Put the stable prefix first and serialize deterministically.** System prompt, tool schemas, output contract, and examples go at the top, byte-for-byte unchanged. Retrieved chunks, user facts, timestamps, and conversation history go at the bottom so you pay full prefill price only for what actually changes. Keep object key ordering deterministic so identical schemas produce identical text.
3. **Stop padding `max_tokens` "just to be safe."** Generous ceilings invite wordy answers, and some serving stacks factor your declared maximum into scheduling and memory reservation even when a response finishes early. Pick a ceiling close to the longest valid output you expect.
4. **Keep structured output schemas compact.** Key names and nesting are output tokens multiplied across every call you make. Trimming bloated field names adds up fast, as long as you stop before the schema becomes unreadable to the next engineer maintaining it.
5. **Stream anything user-facing.** Streaming won't shorten total decode work or trim your bill, yet letting text appear as each token lands makes the sequential wait feel far shorter to the person watching the screen.
