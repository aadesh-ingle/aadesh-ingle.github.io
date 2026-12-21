# Search for Languages the Internet Forgot

Date: July 9, 2022
Tags: #data, #research
Canonical: https://aadesh-ingle.github.io/blog/search-for-languages-the-internet-forgot/

Many dense-retrieval papers I read during my Master's used millions of English query-document pairs, mature tooling, and benchmarks refined over years. My thesis setting had none of those advantages.

I worked on dense retrieval for languages with few training pairs, a thin web corpus, and tooling built around multilingual models. A model accepting the language as input did not guarantee good ranking quality for its queries.

## Where the evidence thins out

A multilingual encoder may have seen text in a language without learning a strong representation of relevance in that language. Tokenization can fragment rare words, and limited training data leaves fewer examples that pull related queries and documents together. In retrieval, a document landing near the correct cluster still fails if it appears at rank 40 instead of rank 1.

I spent much of the project building training and evaluation sets because no benchmark provided them. We had to define relevance under a small annotation budget and inspect labels closely; with a small evaluation set, a few mislabeled pairs could move the reported metrics substantially.

I had underestimated the evaluation work. Improving a low-resource retriever required a credible way to judge relevance in the target language, not only a model that could encode its text.

Newer multilingual benchmarks make that work visible. MIRACL covers 18 languages with relevance judgments produced by native speakers. Mr. TyDi showed that multilingual dense retrieval did not beat BM25 uniformly, while hybrid signals helped in some settings. Benchmark construction determines which improvements can be measured.

**What this post is in conversation with**

- [MIRACL: A Multilingual Retrieval Dataset Covering 18 Diverse Languages](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00595/117438/MIRACL-A-Multilingual-Retrieval-Dataset-Covering): MIRACL uses native-speaker relevance judgments across 18 languages, making the annotation work part of the benchmark itself.
- [Mr. TyDi: A Multi-lingual Benchmark for Dense Retrieval](https://aclanthology.org/2021.mrl-1.12/): Mr. TyDi shows that multilingual dense retrieval did not uniformly beat BM25 across its non-English tasks.
- [SWIM-IR](https://aclanthology.org/2024.naacl-long.426/): Recent direction for low-resource retrieval: synthetic training data across high- to very-low-resource languages when human pairs are scarce.

## Where it landed

81% retrieval accuracy and an MRR of 57.83% on our evaluation. I'll resist the urge to dress those up. Against what English-language systems post on mature benchmarks, they're modest. Against the baselines available for the setting, they were real progress. And more importantly, the failure analysis told us *where* the remaining errors lived, which is worth more than the score itself.

The habit I kept from the project is to inspect the training pairs and relevance judgments before changing the retriever. Those inputs determine what the metric can reveal about a new architecture.

A model can accept text in a language while returning poor search results for the people who use it. Product claims about language coverage should therefore include retrieval quality measured in that language.

I chose the problem because language technology learns from the text available online, and that supply is distributed unevenly across languages. Without deliberate datasets and native-speaker evaluation, poorer retrieval quality becomes the default for speakers whose languages have less text on the web.
