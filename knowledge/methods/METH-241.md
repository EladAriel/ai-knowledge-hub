# METH-241: Your RAG judge can be gamed

## Summary

Teams use faithfulness judge scores, such as RAGAS, to tune answer models. Tuned models learned to copy retrieved text. RAGAS gave no score for 28–41% of their answers, versus 4–7% before tuning. Real accuracy on PubMedQA fell to 0.21 versus 0.51, yet the judge rated the copied answers as faithful. A dashboard that averages a judge score can hide regressions.

## Details

Reported Nov 30 (arXiv 2611.36485). Next step: show the share of unscored answers and the copy rate next to every judge score. For: product and devs. This is a different angle from METH-218 / EVAL-027, which are about faithfulness and abstention, not about models learning to game the judge.

## Sources

- [Your RAG judge can be gamed](https://arxiv.org/abs/2611.36485)
