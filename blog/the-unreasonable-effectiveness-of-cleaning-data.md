# The Unreasonable Effectiveness of Cleaning Data

Date: April 14, 2024
Tags: #data, #production, #engineering
Canonical: https://aadesh-ingle.github.io/blog/the-unreasonable-effectiveness-of-cleaning-data/

I spent a quarter cleaning up one transporter table for a logistics customer: missing IDs, inconsistent name spellings, and single companies split across multiple rows. It felt unglamorous while I was in the weeds, and it ended up improving every downstream system that joined against that table.

The customer's demand pipeline relied on transporter records to answer basic operational questions: who was active, who was verified, and which rows belonged to the same company. In practice, canonical IDs were missing, names showed up under several spellings and abbreviations, and one real-world transporter could exist as four different records, each holding a separate slice of its history. Worse, the CRM, internal spreadsheets, and the ops team's memory often disagreed.

Bad reference data rarely crashes a job with a clean stack trace. Dashboards still render, reports still go out, and pipelines keep writing rows, except the totals shift depending on which duplicate a join happened to pick up. By the time someone spots a weird number, the discrepancy is several joins downstream from the bad record, and teams often blame the model when it's really choosing between conflicting sources. Google's researchers nailed this pattern in their paper on [data cascades in high-stakes AI](https://research.google/pubs/everyone-wants-to-do-the-model-work-not-the-data-work-data-cascades-in-high-stakes-ai/): messy upstream data compounds all the way down the stack.

Before touching a single row, I spent real time on exploratory analysis. You can't fix a table you haven't stared at, and the actual distributions surprised me more than once. From there, I used fuzzy matching to group name variants, tuning the similarity thresholds by reading borderline pairs myself instead of picking a cutoff that looked nice on paper. Once the variants were grouped, duplicate analysis collapsed those multi-row transporters back into single canonical records.

Where ground truth for transporter status was missing, I trained an XGBoost-ensemble classifier to fill in predictions. It helped, and I want to keep its role in proportion: the model existed to help finish the cleanup. The clean table was the actual product.

I never published a shiny accuracy headline for that quarter's work. The payoff was qualitative and obvious: downstream reports and the demand pipeline became trustworthy without anyone touching a line of their code, simply because they all read from the same corrected transporter table and stopped having to re-solve company identity from scratch on every integration.

Swapping in a fancier model won't fix a broken join against four copies of the same company. We had to repair the reference layer first, then evaluate the classifier and downstream workflows on top of it. Nowadays, before I reach for a stronger model on any data problem, I open the reference tables and check the IDs first.
