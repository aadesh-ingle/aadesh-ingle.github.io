# Three Thousand WhatsApp Messages a Day

Date: January 17, 2026
Tags: #llm, #data, #infrastructure
Canonical: https://aadesh-ingle.github.io/blog/structured-demand-from-chaos/

Our logistics customer receives around three thousand WhatsApp messages and another five hundred emails each day. They contain freight demand in free text: a truck type, route, tonnage, and date expressed through abbreviations and multiple languages. The ops team was reading the messages and typing load requests into the CRM by hand.

At that volume, manual capture was slow and messages were missed. An uncaptured request could not be priced, assigned, or followed up, so the data loss had a direct commercial consequence.

An LLM extracts the fields from each message, but most of the engineering work went into moving those fields safely into the customer's system.

## The pipeline we built

What we built is a queue-based ingestion pipeline. Messages come in from WhatsApp and Gmail, get queued, an LLM extracts the structured fields, the extracted entities get mapped against the customer's actual world (vehicle types, locations), and a CRM entry comes out the other end. No human in the typing loop.

Each stage earns its place:

- **The queue** is there because traffic is bursty and providers hiccup. Messages can't be dropped just because a downstream service had a bad minute. Ingestion and processing had to fail independently and retry independently.
- **Extraction** handles the messy part: free text in multiple languages, "32ft sxl needed nagpur to blr tmrw" and a hundred variations of it. This is where LLMs genuinely changed what's feasible. The old regex-and-rules approach dies a slow death against input like this.
- **Mapping** is the stage people underestimate. The model can tell you the message mentions a truck type and two cities. It cannot tell you which canonical vehicle code and which location records those map to in *this* customer's system. Extraction without resolution is trivia. Resolution is what makes a row a CRM can act on.

The prompt stabilized early. We spent more time on retries, deduplication, ordering, and deciding what to do when the same load request arrived through two channels.

The replay story matters more than the prompt story. If the model or mapper improves next month, you should be able to replay yesterday's raw messages through the new pipeline and see exactly which rows would change. Without that, every improvement is also a migration you cannot measure.

**The model is only one signer of the contract**

| Case | Source | Validator | Failure caught |
| --- | --- | --- | --- |
| **Vehicle type** | LLM candidate from message text | Canonical vehicle dictionary + aliases | Model says "truck" when CRM needs a specific code. |
| **Location** | LLM candidate + abbreviation expansion | Customer location table and lane history | Ambiguous city, misspelling, duplicate depot name. |
| **Date** | Relative phrase from message | Message timestamp and business calendar | "Tomorrow" drifting when replayed later. |
| **Demand identity** | Source channel, sender, route, time window, extracted fields | Idempotency key + duplicate search | Same demand creates two CRM rows. |

**What happens when confidence is not enough**

**Trigger:** missing vehicle type, ambiguous city, duplicate candidate, low extraction confidence, or a date that depends on replay time.

**System action:** keep the raw source message, write a pending record with provenance, and route only the uncertain fields for human correction.

**Reviewer action:** choose the canonical vehicle/location, mark duplicate-or-new, and leave the corrected field next to the original candidate.

**Feedback:** promote repeated corrections into alias dictionaries, eval cases, or validation rules. Do not let them disappear into the CRM.

_This is the difference between automation and silent data corruption._

**The raw message is the permanent fact**

**Raw source:** channel, sender, provider message ID, timestamp, original text, attachments, and ingestion version.

**Derived row:** extraction model, prompt version, resolver version, canonical IDs, confidence, and idempotency key.

**Replay mode:** dry-run a new extractor or resolver against old messages, diff the CRM payload, and sample the changed rows before writing.

**Rollback:** keep enough provenance to explain why a CRM row exists and which source event produced it.

_Reprocessing is how a data pipeline learns without losing the original evidence._

## What it does now

The flow runs live for the business at about 97% average accuracy on the demand it processes. That's an average across the flow, not a guarantee on every field. At roughly 3,000 WhatsApp messages and 500 emails a day, the math is simple: structured demand capture happens at a scale and speed no ops team could match by hand, and the misses are the exception to manage rather than the default state of the system.

**The numbers should keep their metadata**

| Claim | Status | Evidence |
| --- | --- | --- |
| Around 3,000 WhatsApp messages and 500 emails per day | Measured | Operational volume observed in the live ingestion channels. |
| About 97% average accuracy | Measured | Average across the demand-processing flow; not a guarantee on every extracted field. |
| Dropped messages mean lost revenue | Believed | Operational judgment from the business workflow: uncaptured demand cannot be priced, assigned, or followed up. |

**What this post is in conversation with**

- [Turning WhatsApp Into Your Document Pipeline](https://shivekkhurana.com/blog/whatsapp-doc-classification-pipeline/): A concrete WhatsApp-to-SQLite-to-classification pipeline with schema and automation details.
- [Mining WhatsApp, WeChat, Alibaba and Gmail](https://theautomatedoperator.substack.com/p/mining-whatsapp-wechat-alibaba-and): A field report on collecting demand from WhatsApp, WeChat, Alibaba, and Gmail before the data reaches an AI workflow.
- [Shipping AI WhatsApp Automation to Production](https://dev.to/ujjawal_tyagi_c5a84255da4/shipping-ai-whatsapp-automation-to-production-lessons-from-growara-3gm8): Covers WhatsApp webhooks, queues, budget caps, confidence checks, and human escalation in a production deployment.
- [WhatsApp Business Platform webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/overview): Official reference for treating incoming WhatsApp messages as webhook events with JSON payloads and source metadata.

At the current volume, the model call is only one possible failure point. A better extractor cannot recover a dropped webhook, distinguish duplicate messages, or map an unknown city to the customer's canonical records. Those are ordinary data-pipeline problems, and we monitor them as such.

The LLM made the message text tractable. The queue, resolver, idempotency key, and review lane made its output safe enough to enter the CRM. That division of responsibility is the part of this system I would reuse.
