# BLEU Lies

Date: November 12, 2022
Tags: #evals, #research
Canonical: https://aadesh-ingle.github.io/blog/bleu-lies/

ROUGE-L 39. BLEU 10.3. Same image-captioning model, same sampled COCO evaluation set, same generated captions.

I'd spent the term training that model, and staring at those two numbers side by side was confusing enough that I finally did what I should've done from the start. ROUGE-L 39 looked like a system roughly doing its job. BLEU 10.3 looked like a system that barely worked. If I'd put either number alone in a report, a reader would've walked away with the wrong impression.

After the score table was already done, I sat down and read hundreds of generated captions next to their actual photos and reference texts. Those two evenings taught me far more than the two weeks I'd spent watching metric curves move.

## What showed up next to the photos

The model was writing fluent sentences with an entity, an action, and a scene. BLEU punished completely valid phrasing changes: `"a man riding a bike"` got dinged against `"person on a bicycle"` because the n-grams didn't line up. Worse, both metrics happily rewarded captions that sounded like COCO English even when they got the photo flat-out wrong. A caption describing a dog where none existed could match COCO wording closely enough to score well, and you'd only catch the hallucination the second you looked at the picture.

The mismatch was straightforward. Both metrics measured surface similarity to reference text, while I actually wanted to know if the caption described the image. [The original BLEU paper](https://aclanthology.org/P02-1040/) was built for cheap, corpus-level machine translation evaluation, where n-gram precision makes more sense than judging a single photo description. Caption-specific metrics try to close that gap: [CIDEr](https://openaccess.thecvf.com/content_cvpr_2015/html/Vedantam_CIDEr_Consensus-Based_Image_2015_CVPR_paper.html) weights consensus across multiple human references, and [SPICE](https://arxiv.org/abs/1607.08822) checks semantic scene structure instead of raw word overlap. Better metrics help, but an aggregate score still hides failure modes until you look at the examples themselves.

## What stuck

A clean results table carries way more authority than it's earned. BLEU's blind spots have been documented in the literature for years, and I still caught myself trusting the table until the numbers contradicted each other.

Now I treat a big split between two reasonable metrics as an alarm bell. When ROUGE-L and BLEU pull that far apart on the same outputs, the disagreement is telling you the numbers aren't measuring what you care about, so it's time to open the raw data.

Reading actual outputs beside their inputs turned into my default first step before I trust any summary score: captions next to photos, extracted fields next to the source message, agent replies next to the thread that triggered them. That's the ground truth every automated metric is trying to approximate anyway.

I pinned a three-word note above my desk after that project: **look at the outputs**.
