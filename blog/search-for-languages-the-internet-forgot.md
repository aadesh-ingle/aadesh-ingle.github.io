# Search for Languages the Internet Forgot

Date: July 9, 2022
Tags: #data, #research
Canonical: https://aadesh-ingle.github.io/blog/search-for-languages-the-internet-forgot/

Most dense-retrieval papers I read during my Master's took a lot of infrastructure for granted: millions of English query-document pairs, mature libraries, and benchmarks refined over years. My thesis sat on the opposite side of that divide. I was working on dense retrieval for low-resource languages with thin web corpora, almost no labeled pairs, and tooling built around general multilingual encoders.

The first surprise was how quickly "supported by the encoder" fell apart in practice. A multilingual model can accept text in a language and still have a weak sense of what counts as relevant in it. Subword tokenizers chop rare words into noisy fragments, and with sparse training examples, related queries and documents never get pulled tight enough in embedding space. In retrieval, landing in roughly the right neighborhood still fails if the answer ends up at rank 40 instead of rank 1.

## Building the yardstick first

I ended up spending far more time building training and evaluation sets than tweaking model architectures, because there wasn't an existing benchmark to download. We had to define relevance under a small annotation budget and audit labels by hand. When your evaluation set is small, even a handful of bad labels swings the reported numbers enough to send you chasing ghosts.

I'd underestimated how central that evaluation work was. Improving a low-resource retriever depends on having a credible way to judge relevance in the target language before you change a single weight.

Newer multilingual benchmarks put that annotation work front and center. [MIRACL](https://direct.mit.edu/tacl/article/doi/10.1162/tacl_a_00595/117438/MIRACL-A-Multilingual-Retrieval-Dataset-Covering) covers 18 languages with native-speaker relevance judgments baked into the dataset from the start. Earlier, [Mr. TyDi](https://aclanthology.org/2021.mrl-1.12/) found that multilingual dense retrieval didn't even beat plain BM25 across the board; hybrid scoring was often needed. And [SWIM-IR](https://aclanthology.org/2024.naacl-long.426/) comes at the data shortage from the other side by generating synthetic training pairs when human ones are scarce. Whatever method you try, the benchmark decides what progress you can actually see.

## Where the numbers landed

On our evaluation set, we reached 81% retrieval accuracy and an MRR of 57.83%. I won't dress those numbers up. Next to what English systems post on mature benchmarks, they're modest. Against the baselines available for that setting, they were real progress. Even more useful than the headline score was the failure analysis showing *where* the remaining errors lived.

The habit that stuck with me from that thesis is simple: inspect the training pairs and relevance judgments before touching the retriever. If the labels are shaky or thin, swapping architectures just generates noise.

I picked this problem because language systems learn from whatever text happens to exist online, and that supply is wildly uneven across languages. An API can claim support for a language and still hand back terrible search results to the people who speak it. Without deliberate datasets and native-speaker evaluation, weak retrieval stays the default for any language with less text on the web.
