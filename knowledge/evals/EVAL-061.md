# EVAL-061: Eval: citation support check

## Summary

About half a day (Dec 8). Take 40 real answers and split each into separate claims. Mark each claim one of three ways: the cited passage supports it, it's cited but the passage doesn't support it, or it has no citation. Track the share of supported claims. When a claim fails, check whether the right passage was retrieved at all, so you know whether to fix retrieval or the answer step.

## Details

This is the eval to try from the Dec 8 end-to-end notes. The matching pipeline practice is PIPE-053 (build one thin slice first). It is not the same as EVAL-007 (ALCE citation recall and precision): the check is a three-way label per claim, plus a check of whether the right passage was retrieved, so a failure can be sent to retrieval or to the answer step.

## Sources

- [PIPE-053: end-to-end — build one thin slice first](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-053.md)
