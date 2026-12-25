# METH-433: CLS-RSI: harness self-improvement that breaks answers that were correct (Adopt)

## Summary

Problem: every harness change that raises the benchmark average is kept, but a rule learned from a few failures can break answers that were correct. Solution: a "wake" stage accepts a skill only if it fixes more than it breaks, in a paired check. A "sleep" stage folds it into the core only if held-out tasks are not hurt. Why it matters: average 77.11 vs 68.35 for the strongest of 12 methods, on 9 benchmarks. Caveats: authors' results only, and it needs outcomes that can be verified. Recurring topic: skill self-improvement (since Nov 22). Next: Adopt, low effort: test every new rule on tasks that were already solved too.

## Details

Reported Dec 22.

## Sources

- [CLS-RSI (arXiv 2612.35114)](https://arxiv.org/abs/2612.35114)
