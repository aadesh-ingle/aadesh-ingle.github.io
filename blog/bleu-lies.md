# BLEU Lies

Date: November 12, 2022
Tags: #evals, #research
Canonical: https://aadesh-ingle.github.io/blog/bleu-lies/

I spent this term building an image captioning model. The classic setup, trained and evaluated on sampled COCO data. It landed at ROUGE-L 39 and BLEU 10.3, and I want to write down what those two numbers taught me, because it wasn't about captioning.

ROUGE-L of 39 suggested a system that was roughly doing its job, while BLEU of 10.3 suggested one that was barely functional. Both scores came from the same outputs and references. Reporting either number alone would have given a distorted picture of the model.

I read hundreds of captions beside their images and references. That inspection began after the score table was complete, and it explained more of the model's behavior than either aggregate metric.

## What the numbers couldn't see

The model produced fluent sentences with an entity, action, and scene. BLEU penalized acceptable wording changes such as "a man riding a bike" against "person on a bicycle." Both metrics could also reward reference-like phrasing that described the image incorrectly, including captions that invented an object.

The metrics measured similarity to reference text. My evaluation question was whether the caption described the image correctly. Semantic substitutions and hallucinated objects exposed the difference between those two targets.

Some incorrect captions still scored well. A sentence describing a dog where none existed could match COCO phrasing closely enough to pass an n-gram comparison. Reading the caption beside the image exposed that failure immediately.

BLEU was designed for corpus-level machine translation rather than judging whether one caption described one image. CIDEr incorporates consensus across references, and SPICE evaluates semantic scene content. Those metrics address parts of the mismatch, but I still need output inspection to identify the failures hidden by an aggregate score.

**What this post is in conversation with**

- [BLEU: a Method for Automatic Evaluation of Machine Translation](https://aclanthology.org/P02-1040/): The original BLEU paper is useful context because BLEU was designed for cheap corpus-level MT evaluation, not image-understanding diagnosis.
- [CIDEr: Consensus-Based Image Description Evaluation](https://openaccess.thecvf.com/content_cvpr_2015/html/Vedantam_CIDEr_Consensus-Based_Image_2015_CVPR_paper.html): Introduces a caption metric based on human consensus, which is closer to the captioning problem than raw n-gram precision alone.
- [SPICE: Semantic Propositional Image Caption Evaluation](https://arxiv.org/abs/1607.08822): SPICE shows why n-gram overlap is neither necessary nor sufficient for approximating human caption judgment.

## What I changed after that

Written down so I don't let a clean table do too much work:

1. **A single number is a summary of a judgment, not the judgment itself.** The metric was designed by someone, for some purpose, with known failure modes. BLEU's are documented in the literature going back years, and I still got fooled, because a number on a results table radiates more authority than it has earned.
2. **When two reasonable metrics disagree this much, the disagreement is information.** It's the evaluation telling you it doesn't capture what you care about, and that you'd better go look with your own eyes.
3. **Reading the outputs is not the unscientific fallback.** It's the ground truth the metrics are approximating. I found more real problems in two evenings of reading captions than in two weeks of watching scores.

Before trusting a metric, I inspect it beside the artifacts it summarizes: captions with images, extracted fields with source messages, and agent replies with the conversation that produced them.

I pinned a three-word note above my desk: **look at the outputs**. The models and metrics will change, but I expect to keep that part of the evaluation process.
