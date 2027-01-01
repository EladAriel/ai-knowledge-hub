# EVAL-080: Eval: "hand it the page"

## Summary

Under a day, from the Dec 25 review. Take 20 wrong answers and rerun each with only the correct passage. If it's now right, the problem was search. If it's still wrong, the problem is in the answer step (prompt or model).

## Details

From a Dec 25 review (stage: end-to-end). In one small study (arXiv, Dec 23), 9 of 18 wrong answers stayed wrong even with the right passage in front of the model. It goes with PIPE-070. Related: EVAL-043 (which stage broke first, stage-blame on 30 failed questions).

## Source notes

### Procedure

This evaluation is called "hand it the page" and takes under a day to run.

1. Collect 20 wrong answers.
2. Rerun each one, giving the model only the correct passage.

### Interpreting the results

- **The answer is now correct:** the problem was in search.
- **The answer is still wrong:** the problem is in the answer step, either the prompt or the model.

### Supporting evidence

- In one small study (arXiv, Dec 23), 9 out of 18 wrong answers remained wrong even when the correct passage was placed in front of the model.

## Sources

No public source link is available.
