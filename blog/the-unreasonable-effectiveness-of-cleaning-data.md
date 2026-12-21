# The Unreasonable Effectiveness of Cleaning Data

Date: April 14, 2024
Tags: #data, #production, #engineering
Canonical: https://aadesh-ingle.github.io/blog/the-unreasonable-effectiveness-of-cleaning-data/

I spent a quarter working on transporter records for a logistics customer: missing identifiers, duplicate companies, and fuzzy matching across inconsistent names. The work affected every downstream system that joined against that table.

The customer's demand data depended on transporter status: who was active, who was verified, and which rows represented the same company. Identifiers were missing, names appeared under several spellings, and one transporter could exist as four records with different pieces of history. Dashboards and reports still rendered, but their totals depended on which duplicate a join happened to find.

Dirty reference data often produces plausible outputs rather than errors. Analyses, automations, and decisions inherit the duplicated or missing records, and the discrepancy may be several joins away from its source by the time someone notices it.

**The failures cleaning actually removes**

| Case | What it looks like | Downstream cost |
| --- | --- | --- |
| **Alias drift** | One transporter or location appears under several spellings and abbreviations. | History fragments; retrieval and reporting undercount the entity. |
| **Duplicate entities** | The same real-world company exists as multiple rows with partial truth in each. | Status, verification, and demand history disagree depending on which row was joined. |
| **Missing IDs** | Systems pass names where canonical identifiers should exist. | Every integration re-solves identity from scratch. |
| **Conflicting truth** | CRM, spreadsheet, and ops memory disagree. | The model gets blamed for choosing between bad sources. |

**What this post is in conversation with**

- [Data Cascades in High-Stakes AI](https://research.google/pubs/everyone-wants-to-do-the-model-work-not-the-data-work-data-cascades-in-high-stakes-ai/): Documents how neglected data problems propagate through high-stakes ML systems and become harder to diagnose downstream.
- [Data-Centric Artificial Intelligence](https://arxiv.org/html/2212.11854v4): Surveys data-centric methods that improve system performance by changing datasets rather than model architecture.
- [Data Cleaning and Machine Learning: A Systematic Literature Review](https://arxiv.org/abs/2310.01765): Catalogs cleaning tasks that show up in real ML systems: label cleaning, entity matching, outlier detection, imputation, and more.

## The cleanup

- **Thorough EDA before touching anything.** You cannot fix data you haven't actually looked at, and the distributions surprised me more than once.
- **Fuzzy matching to resolve name variants,** with thresholds tuned by reading the borderline cases myself rather than picking a similarity score that felt right.
- **Duplicate analysis** to collapse the multi-entity transporters back into single records.
- **An XGBoost-ensemble classifier** to predict transporter status where ground truth was missing. Useful, but I want to be precise about its place: the model existed to serve the cleanup. The cleanup was the product.

I never published an accuracy headline for this work. The recorded outcome was qualitative: downstream systems could use the transporter table without repeatedly resolving the same identity conflicts.

## Value that compounds

The demand pipeline became more trustworthy without a change to its own code because it read the same corrected transporter table. The cleanup affected each report and workflow that depended on those canonical records.

Model changes could not repair joins against duplicated companies or missing identifiers. We had to correct the reference layer first, then evaluate the classifier and downstream pipeline on top of it.

Before adding a more capable model to a data system, I now inspect the identifiers and reference tables it will depend on. Errors there survive model upgrades and propagate into every feature that reads them.
