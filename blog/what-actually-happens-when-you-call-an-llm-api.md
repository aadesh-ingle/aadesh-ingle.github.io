# What Actually Happens When You Call an LLM API

Date: August 9, 2025
Tags: #llm, #infrastructure, #production
Canonical: https://aadesh-ingle.github.io/blog/what-actually-happens-when-you-call-an-llm-api/

I sketched this for a client after the third time someone asked why "the model" got slower at six in the evening. Most teams start with a simple picture in their head:

```text
prompt -> model -> answer
```

That picture works fine in a notebook. Once you ship to production, it explains almost nothing that goes wrong: the sudden 429s, identical prompts with wildly different latencies, a bill that doesn't match your math. A better debugging model breaks the call into stages:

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

Every provider wires up its internal infrastructure differently, and some of those boxes are observable over the API while others are conceptual inference steps. Even as a rough sketch, splitting the call up helps because production bugs show up in the gateway, the queue, the network, or your own loop just as often as they show up in the model.

## Gateways, rate limits, and token counts

When a 429 comes back, people immediately assume the model is overloaded. The status code by itself doesn't tell you much. Depending on the provider, a 429 can mean you tripped a requests-per-minute cap, a tokens-per-minute cap, a concurrency cap, or temporary service-side throttling. Read the response body and rate-limit headers (like the limit fields documented in [OpenAI's rate limits guide](https://developers.openai.com/api/docs/guides/rate-limits)) before changing code. Request-rate limits push you toward batching or spacing calls out. Token-rate limits push you toward shorter prompts or a higher tier. Concurrency limits mean you need a queue on your side.

Save the provider's request ID next to your own trace ID on every call. If your logs only say "OpenAI 429" or "Vertex timeout," you've thrown away the single identifier that support, billing, and post-incident reviews all ask for.

Right behind the gateway sits tokenization, which is where your bill actually gets set. Text-generation APIs convert text into token IDs before running inference, and metering runs on tokens instead of characters. Prose, code, and JSON tokenize at different densities depending on the tokenizer and the exact strings. Verbose JSON keys, repeated context, and bloated schemas inflate counts fast. Whenever an invoice looks wrong, check the reported input and output token counts first.

## Routing and queueing

Calling a named endpoint doesn't guarantee every request lands on the same machine. Behind that name, a provider may route across serving pools, regions, hardware generations, or internal variants, and you can't see those choices from the outside. Routing shifts can explain sudden latency or behavior changes, though a single trace never proves it. If your app relies on fragile model quirks, your eval suite will catch regressions. Guessing about private routing won't.

Queueing is the other usual suspect behind a six-o'clock slowdown. Heavily utilized GPU pools behave like any other saturated service: once utilization approaches capacity, a small bump in traffic produces a big jump in wait time. Standard queueing theory applies here. Still, an external trace can't prove the provider's cluster was saturated or tell you which internal queue backed up. Treat "the model got slower" as a symptom and check the timing segments you actually recorded.

In practice, that changes how we instrument latency. Log time to first token (TTFT) and inter-token latency separately, since each points to a different bottleneck. Set timeouts against the p95 and p99 tail you measure in production, and treat variance on identical prompts as normal behavior.

## Prefill, decode, and streaming

Once a request leaves the queue, inference splits into two distinct phases: prefill and decode (Jatin Bansal's [inference latency breakdown](https://jatinbansal.com/ai-engineering/inference-latency/) is a clear walkthrough of the mechanics, and [this post on disaggregated inference](https://blog.prompt20.com/posts/disaggregated-inference/) goes deeper on why serving stacks separate them).

Prefill processes the whole prompt in parallel and builds the cached state needed for generation. Decode runs sequentially: each new output token depends on everything generated before it. Serving stacks still batch requests, parallelize matrix math inside each step, or use techniques like speculative decoding, but that step-by-step dependency makes long responses slow. When outputs stretch to hundreds or thousands of tokens, decode dominates total latency, which makes output length one of the biggest knobs you control.

That split also explains why streaming helps. Sending events as tokens arrive lets the user start reading early, cutting perceived wait time dramatically. Total decode work, token usage, and protocol overhead stay roughly the same; you're changing when text hits the screen.

A long prompt and a long output leave completely different footprints in a trace. A huge prompt pushes up TTFT, while a wordy answer stretches decode time. If you only log total duration, those two problems look identical.

## Tool calls stay on your side

Passing a tool schema to the API gives the model a structured way to ask for a function call. Your custom code still lives on your servers. As [OpenAI's function calling guide](https://developers.openai.com/api/docs/guides/function-calling) lays out, your application owns the whole loop: the model proposes a call, your code validates the arguments and runs it, you append the matching tool output for the next turn, and your policy decides how to recover when execution fails.

## What to log and how we debug

After debugging enough weird incidents, we settled on a compact set of fields to log on every request: our trace ID, the provider request ID, tenant, route, provider, model (plus model version when exposed), prompt version, and tool schema version. Right alongside those, we record input tokens, cached input tokens (useful if you rely on [prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)), output tokens, requested max output, streaming on or off, retry count, finish reason, and any safety or refusal signal. For timing, we split out queue wait when known, TTFT, median inter-token latency, total duration, and the timeout budget.

That logging changed our day-to-day habits. We cap output lengths anywhere a long answer isn't the product. We classify 429s from the returned headers and payloads instead of lumping them together, and we treat queueing as a hypothesis to test when latency drifts.

Most of all, we follow a strict debugging order. First, check what limit or transient error the response reported. Second, check which timing segment got slower. Third, check whether input or output token counts shifted. Only after you've ruled those out is it worth blaming the model.
