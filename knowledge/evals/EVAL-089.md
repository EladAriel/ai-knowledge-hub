# EVAL-089: Eval: check the labels behind your judge (Adopt)

## Summary

From the Dec 30 review (about 2 hours): (1) Take 30 agent runs used to check your LLM judge. (2) Grade each one by hand on whether the agent followed the required procedure, not just whether the end result was right. (3) Count how many original labels you disagree with. A Dec 28 paper found 23% disagreement on sampled runs from public benchmarks. Bad reference labels can make a bad judge look good.

## Details

From a Dec 30 review (devs, product). The same paper, "The Label Is Not the Truth", was covered in another Dec 30 review: the benchmark label is not the truth. Problem there: LLM judges are calibrated against benchmarks that check only the final result, not whether the agent followed the working procedures. Solution: give the judge the full procedure with a short instruction, and test it against human labeling according to the same procedure. Why it matters: in 23% of sampled runs, the benchmark label disagreed with the human reviewers. A judge that looked 81% accurate dropped to 76%. On policy procedures the judge reached 90%, but on decision-making procedures it also needed solved examples. Caveat: single author. The reliability of judges and tests has been a recurring topic for almost two weeks. Suggested next step: Adopt, low effort: check a sample of your judge against human labeling according to the procedure. Checking the labels behind the judge overlaps with the existing practice of recalibrating the reviewer model.

## Source notes

### Evaluation procedure

This evaluation is for developers and product teams and takes about 2 hours.

1. Select 30 agent runs that were used to evaluate your LLM judge.
2. Manually grade each run according to whether the agent followed the required procedure, rather than only checking whether the final result was correct.
3. Count the original labels with which you disagree.

A paper from Dec 28 found disagreement in 23% of sampled runs taken from public benchmarks. Incorrect reference labels can make a poor judge appear good.

### Paper: "The Label Is Not the Truth"

- **Problem:** LLM judges are calibrated on benchmarks that evaluate only the final outcome, without checking whether the agent followed the working procedures.
- **Solution:** Provide the judge with the complete procedure and a short instruction, then evaluate the judge against human labels produced according to that same procedure.
- **Findings:** For 23% of the sampled runs, the benchmark label differed from the human reviewers' judgment. A judge whose accuracy appeared to be 81% fell to 76%. On policy procedures, the judge achieved 90%, but for decision-making procedures it also required solved examples.
- **Caveat:** The paper has a single author.
- The reliability of judges and tests has been a recurring subject for almost two weeks.
- **Next step:** Adopt, low effort. Check a sample of your judge's decisions against human labels based on the procedure.

## Sources

- [Paper on judge reference labels (arXiv, Dec 28)](https://arxiv.org/abs/2612.45506)
