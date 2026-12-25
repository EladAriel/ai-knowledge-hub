# EVAL-079: Eval: neighbor-damage test

## Summary

Under a day (Dec 24). (1) Pick one recent fix to a prompt, note or doc. (2) Rerun 10 questions it should fix, plus 20 nearby questions that passed before. (3) Pass = the 10 improve and none of the 20 break.

## Details

The Dec 24 eval to try. It goes one step past the regression suite in EVAL-013: that suite reran old failures, and this test checks the cases next to the fix. It is the eval counterpart of METH-449, where rewriting a saved lesson too broadly broke nearby rules that were still correct (0 of 36). Goes with PIPE-069.

## Sources

- [When Useful Experience Fails Silently (arXiv, Dec 23)](https://arxiv.org/abs/2612.38409)
