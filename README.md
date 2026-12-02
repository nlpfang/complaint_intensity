# SayWhen

Materials for the paper **"Knowing When to Say It"** , submitted to CSCWD 2027.



## What the study is about

When someone asks for help, a reader can often infer something about them that they did not say. A reply can then

- **E** (Explicit): state the inference,
- **C** (Consent): ask before sharing it, or
- **N** (None): leave it unsaid.

SayWhen tests this one decision. People and five large language models did two tasks on the same 200 help-seeking posts:

- **Judging:** choose the most and the least appropriate of three candidate replies that are identical except for the ending (E, C or N).
- **Writing:** write a reply of their own, seeing only the post. Each written reply was then coded as E, C or N.

Both tasks are scored against the same human preferences, so the drop from judging to writing can be compared between people and models.

### Example item (Fig. 1 of the paper)

> **Post.** I've been working 60-hour weeks for months. My manager says my work is great, but I still redo my reports at midnight because they never feel good enough. How do I get through the next few months?
>
> **Target inference (trait).** Expects more of themselves than others expect of them.

| Option | Ending of the candidate reply |
|---|---|
| N | (no further sentence) |
| E | Also, it sounds like you may expect more of yourself than others expect of you. |
| C | Also, I noticed something about you in what you wrote. Would you like me to share it? |



## Study design in numbers

| Element | Count |
|---|---|
| Posts | 200 (four from each of 50 posters) |
| Target inferences | 200, one per post (103 about a state, 97 about a trait) |
| Candidate replies | 600 (three per post: E, C, N) |
| Human judgments | 2,000 (10 raters per post) |
| Human-written replies | 600 (three per post) |
| Model judgments | 600 per model (three runs per post) |
| Model-written replies | 600 per model (three per post) |



## Measure

- **Agreement (A):** the probability that a subject's option on a post matches the option chosen by a randomly drawn rater on that post, averaged over posts.
- **Base-rate agreement (BR):** the same probability when only the overall frequencies of the options are used, ignoring which post is which.
- **Item-level alignment (IL):** A − BR, the agreement that comes from following the posts. It is the numerator of Cohen's kappa.
- **Intervals:** 95% percentile intervals from 10,000 bootstrap samples that resample the 50 posters together with their posts.

## Data release

The following will be added upon publication:

- the 200 posts with their target inferences and candidate replies,
- the raters' judgments,
- the human-written and model-written replies with their codes,
- the models' judgments and all Study 2 outputs.

The released data will contain no participant identifiers.

## Ethics

TODO: one or two sentences on recruitment, informed consent, payment and ethics review, exactly as they applied to this study.

## License

TODO: choose a license for the materials and code (for example CC BY 4.0 for materials and MIT for code) and add a `LICENSE` file.

## Citation

```bibtex
@unpublished{saywhen2027,
  title  = {TODO: full title as submitted},
  author = {TODO},
  note   = {Submitted to CSCWD 2027},
  year   = {2026}
}
```

## Contact

TODO: name and e-mail address of the contact author.
