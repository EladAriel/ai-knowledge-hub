# METH-276: DR Tulu 2 + DR-Anything: train a small research agent on your own documents (Pilot)

## Summary

Training a research agent usually needs calls to a commercial search API. That is expensive, rate-limited, and hard to turn into training questions on internal documents. Ai2's DR Tulu 2 and DR-Anything build questions and verifiers from a document collection, and run search locally instead of on the web (search wait was 233× shorter). The model is 4B, trained with RL only, with no distillation from a large model. The results are reported by Ai2 only: 49.3 vs 50.2 for a model 100× larger, and "no sim-to-real gap." Small open models have come up before (14 November, 1 December, 2 December). Recommendation: Pilot. Effort: medium-high. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 3.

## Sources

- [Ai2: DR Tulu 2 + DR-Anything](https://allenai.org/blog/dr-tulu2)
- [arXiv 2612.02821](https://arxiv.org/abs/2612.02821)
