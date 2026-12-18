# METH-349: Activation Contexts: the harness injects information straight into the model (Watch)

## Summary

Compaction, subagent answers and retrieval compress information into text, and information is lost along the way. Solution: the harness injects the information directly into the frozen model, as embeddings or KV. Only small sub-models are trained. Results: QA, same accuracy with 9–19x fewer tokens; LongHealth, 79.5% with 10x fewer tokens; compaction 5.6x faster. Why it matters: it needs an open-weight model and control of inference. The results are the authors' only, and the idea continues Cartridges, so it is not entirely new. Recommendation: Watch, high effort, 3/5, 2/5.

## Details

Reported Dec 12.

## Sources

- [Activation Contexts (arXiv 2612.15697)](https://arxiv.org/abs/2612.15697)
