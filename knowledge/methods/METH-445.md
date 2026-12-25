# METH-445: Don't restart an agent just because it starts badly

## Summary

Problem: with several agents open, it's tempting to kill the one that looks lost. Fix: let it reach its normal budget. Step in on hard evidence, such as a wrong goal or a risky action. Why it matters: across 147,002 recorded runs, early signs predicted which attempt at a task would fail no better than a coin flip. Continuing solved more for fewer tokens than starting over in 216 of 224 setups; most of the rest were ties (preprint; replayed runs, small token budgets). Caveat: this is about restarting from zero. A fresh session with handoff notes is a different case. Next: before you stop a run, name the evidence. If it's only a feeling, let it continue.

## Details

Reported Dec 23 (managing multiple agents).

## Sources

- [Early-stop prediction study (arXiv 2610.35971)](https://arxiv.org/abs/2610.35971)
