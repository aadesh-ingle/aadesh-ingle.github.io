# What Actually Happens When You Call an LLM API

Date: August 9, 2025
Tags: #llm, #infrastructure, #production
Canonical: https://aadesh-ingle.github.io/blog/what-actually-happens-when-you-call-an-llm-api/

I started sketching this for a client after the third time someone asked me why "the model" got slower at six in the evening. The mental model most teams carry is:

```text
prompt -> model -> answer
```

That model is fine right up until production, where it explains none of the things that actually happen to you: the 429s, the latency that varies for identical prompts, the bill that doesn't match intuition. A more useful operational model looks like:

```text
prompt
-> gateway (auth, quotas, rate limits)
-> tokenizer
-> router
-> scheduler / queue
-> prefill
-> decode, one token at a time
-> safety checks
-> complete response or streamed response events
-> billing and logs
```

This is an operational model rather than a description of any provider's private infrastructure. The stages differ by provider, and some boxes describe observable API behavior while others describe conceptual inference work. It is still a better debugging model than treating the endpoint as a single model process because production symptoms can originate in the gateway, scheduler, network, or application loop.

## The request path: what crosses the API boundary

What crosses the boundary between your application and the provider, and what evidence comes back?

Debug from the evidence that crosses that API boundary rather than inferring private provider behavior from a single trace.

## The gateway: where 429 shows up

A 429 feels like "the model is overloaded," but the status alone does not establish the cause. A 429 can mean that a documented request, token, or concurrency limit was reached; some providers also use it for temporary service-side throttling or capacity pressure. Read the error details and rate-limit headers before choosing the fix: request-rate limits may want batching or spacing, token-rate limits may want shorter prompts or a different tier, and concurrency limits may want a queue on your side.

The provider request ID matters here. Save it with your own trace ID. If you only log "OpenAI 429" or "Vertex timeout," you have thrown away the one handle support, billing, and incident review can all use later.

## The tokenizer: where the bill is decided

Most text-generation APIs turn your text into token IDs before inference, and usage is usually metered in tokens rather than characters. Compression varies: prose, code, and JSON can produce different counts, but which representation costs more depends on the tokenizer and the exact text. Verbose keys, long schemas, and repeated context can make a structured representation costlier than a compact one. When a bill surprises you, inspect the token counts before blaming the nominal prompt length.

## The router: why "the model" isn't one thing

The endpoint name you call is a label, not proof that every request reaches one fixed machine. A provider may route work across serving pools, regions, hardware, or model variants, but those decisions are provider-specific and often invisible to callers. Routing is therefore a possible explanation for changed latency or behavior, not a hidden fact you can infer from one trace. If your system silently depends on behavioral quirks, evals will reveal changes. Guesses about private routing will not.

## The queue: one reason latency can double

GPU serving can be queue-sensitive in the way all heavily utilized systems are: near saturation, small increases in load can produce large increases in waiting. That's queueing theory, not an AI-specific law. Queueing is one possible cause of a six-o'clock slowdown, but an API trace alone does not prove the provider was at peak load or reveal which internal queue was involved. Treat "the model got slower" as a symptom, then use the timing and provider evidence you actually have.

The practical consequences for anyone integrating:

- **Log latency in segments**, not as one number. Time to first token and time between tokens have different causes and different fixes.
- **Expect variance**, and design timeouts around the tail you observe, not the average you were promised.
- **Same prompt, different latency is normal**, not a bug to file.

## Prefill and decode: the two-act structure

Prefill processes the prompt with substantial parallelism and prepares state used during generation, although the exact implementation varies. Autoregressive decode then produces token positions in sequence because each new token depends on earlier output. That sequential dependency limits parallelism across output positions, even though serving systems can still parallelize model computation, batch requests, or use techniques such as speculative decoding. For long responses, decode can dominate end-to-end latency, which makes output length a practical lever.

This split also explains streaming. It is not just a UX flourish: delivering response events as output becomes available can reduce perceived waiting. Streaming does not remove the decode work, token usage, or protocol overhead; it changes when the user can begin reading, not how much generation happened.

Where did the elapsed time go after this illustrative request entered the service?

A long prompt and a long output leave different trace shapes, so time to first token and decode time need separate measurements.

**The fields that make an LLM request debuggable later**

**Identity:** request ID, tenant, route, provider, model, model version if exposed, prompt version, and tool schema version.

**Shape:** input tokens, cached input tokens, output tokens, max output requested, streaming on/off, retry count, and finish reason.

**Timing:** queue wait if known, time to first token, median inter-token latency, total duration, and timeout budget.

**Outcome:** final status, provider request ID, rate-limit ledger hit if available, safety/refusal signal, and the trace pointer you will need during the incident review.

_The exact names do not matter. Keeping the segments separate does._

## Tool calls: the application owns the loop

A tool definition gives the model a vocabulary for requesting work; it does not move your custom function into the provider's infrastructure. Who executes the requested tool, and why does the model receive another turn afterward?

The application owns the loop: the model proposes a call, the application executes it only after validation, matching output is appended for the next model turn, and application policy decides what happens when execution fails.

**What this post is in conversation with**

- [Life of an inference request in vLLM](https://news.ycombinator.com/item?id=44407058): Discussion of the vLLM request lifecycle, including prefill, decode, KV cache, continuous batching, and cache-aware routing.
- [How Modern LLM Inference Works](https://blog.prompt20.com/posts/disaggregated-inference/): Detailed explanation of prefill/decode mismatch, KV-cache transfer, prefix caching, and goodput under SLA.
- [Inference Latency: Prefill, Decode, and Batching](https://jatinbansal.com/ai-engineering/inference-latency/): Clear vocabulary for queueing, TTFT, TPOT/ITL, and end-to-end latency.
- [OpenAI text generation](https://developers.openai.com/api/docs/guides/text): Official reference for Responses requests, instructions, output_text, and why the output array can contain more than message text.
- [OpenAI rate limits](https://developers.openai.com/api/docs/guides/rate-limits): Official reference for interpreting rate-limit errors and the limit information exposed to callers.
- [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching): Documents cached-token accounting and the stable-prefix requirement, making cache behavior observable in an application trace.
- [OpenAI streaming API responses](https://developers.openai.com/api/docs/guides/streaming-responses): Official reference for stream=true and server-sent events in the Responses API.
- [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs): Official reference for schema-constrained output and streaming structured data safely.
- [OpenAI function calling](https://developers.openai.com/api/docs/guides/function-calling): Official reference for tool calls, tool outputs, and why tool orchestration is an application loop.
- [Mastering LLM Techniques: Inference Optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/): Explains KV-cache memory, batching, and decode constraints from the serving side of the system.

## What I actually changed after internalizing this

We cap output lengths where a long answer is not the product. We log provider, model version, and segmented latency on every request. We classify 429s from the returned evidence instead of assuming one cause, and we test queueing as one hypothesis when latency drifts.

The diagnostic order matters. First ask which limit or transient condition the response identifies. Then ask which segment got slower. Then ask whether input or output shape changed. Only after those questions should "the model got worse" become the leading theory.

These practices come from treating the API as a distributed service with observable boundaries, variable load, and failure modes outside the model weights.
