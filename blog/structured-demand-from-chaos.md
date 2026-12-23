# Three Thousand WhatsApp Messages a Day

Date: January 17, 2026
Tags: #llm, #data, #infrastructure
Canonical: https://aadesh-ingle.github.io/blog/structured-demand-from-chaos/

`"32ft sxl needed nagpur to blr tmrw"`

One of our logistics customers gets roughly 3,000 WhatsApp messages and 500 emails like that every single day. Each one is a real freight request buried in abbreviations, typos, and mixed languages: a truck type, a route, tonnage, and a pickup date. For a long time, the ops team read them by hand and typed load requests into the CRM.

At that volume, manual entry falls behind fast and messages slip through the cracks. Any request that never makes it into the CRM can't be priced, assigned, or followed up on, which turns missed messages directly into lost business.

An LLM handles the messy reading step, though most of the real engineering went into everything surrounding the model call so those extracted fields could enter the CRM safely.

## Beyond the extraction prompt

Messages arrive from WhatsApp and Gmail, land on a queue, pass through an LLM extractor, get resolved against the customer's actual catalog of vehicles and locations, and come out as CRM entries without a human retyping them. Anyone who has tried [mining demand out of WhatsApp and Gmail](https://theautomatedoperator.substack.com/p/mining-whatsapp-wechat-alibaba-and) knows how messy these channels get.

The queue sits up front because logistics traffic comes in bursts and upstream providers hiccup. You can't drop a customer's load request because a downstream API had a bad minute, so ingestion and processing have to fail and retry independently.

Extraction is where LLMs genuinely earn their keep. Regex and rule trees fall apart on multilingual shorthand like `32ft sxl needed nagpur to blr tmrw` and a hundred regional variations of it. Surprisingly, the extraction prompt stabilized pretty early.

Mapping is the part everyone underestimates. An LLM can tell you a message asks for a truck between two cities, but it has no idea which canonical vehicle code or depot record those words correspond to inside *this* customer's CRM. Until an extracted string resolves to a real ID, you just have interesting JSON. We spent far more time on retries, deduplication, message ordering, and handling the same load request arriving on both WhatsApp and email than we ever spent tweaking the prompt.

Here's how we split responsibility between the model's candidate output and deterministic validation:

| Field | Candidate source | Validator | Failure caught |
| --- | --- | --- | --- |
| **Vehicle type** | LLM candidate from message text | Canonical vehicle dictionary + aliases | Model outputs "truck" when the CRM expects a specific code. |
| **Location** | LLM candidate + abbreviation expansion | Customer location table and lane history | Ambiguous city, misspelling, or duplicate depot name. |
| **Date** | Relative phrase from message | Original message timestamp and business calendar | "Tomorrow" drifting to the wrong day during a later replay. |
| **Demand identity** | Source channel, sender, route, time window, extracted fields | Idempotency key + duplicate search | The same load request creating two CRM rows. |

## Replaying yesterday and catching the uncertain rows

Over time, replayability turned out to matter more than prompt polish. Every raw message stays stored as the permanent record: channel, sender, provider message ID, original timestamp, untouched text, attachments, and ingestion version. Every derived CRM row tracks which model, prompt version, resolver version, canonical IDs, confidence score, and idempotency key produced it.

When we improve the extractor or update an alias table next month, we can dry-run yesterday's raw messages through the new pipeline, diff the resulting CRM payloads, and inspect the rows that changed before writing anything live. That same provenance lets us explain why any row exists in the CRM and trace it back to the source event if we need to roll something back. Anchoring relative phrases like "tmrw" to the original message timestamp is what keeps those replays honest.

When confidence drops (a missing vehicle type, an ambiguous city, a possible duplicate, or a shaky date), the pipeline stops short of writing straight to the CRM. It keeps the raw source message, saves a pending record with full provenance, and routes only the uncertain fields to a review lane. A reviewer picks the canonical vehicle or location, marks whether it's a duplicate or a new load, and leaves the fix right next to the model's original guess. We feed repeated reviewer corrections back into alias dictionaries, validation rules, and eval cases so the system stops asking the same question twice.

In production, the pipeline averages around 97% accuracy across the demand flow. I want to be careful with that number: it's a measured flow average across roughly 3,000 WhatsApp messages and 500 emails a day, and it's definitely no guarantee on every single extracted field. Still, it flipped the ops team's job from typing thousands of messages by hand to handling the uncertain edge cases and misses.

At this volume, the model call is just one piece that can break. A smarter LLM won't save a dropped webhook, deduplicate a cross-channel request, or map a brand-new depot abbreviation on its own, so we monitor the whole thing like an ordinary data pipeline.
