# METH-335: TMerge: parallel agents without collisions (Pilot)

## Summary

Several agents (or an agent and a person) working on the same environment overwrite each other, and with separate environments it is hard to merge the work. The fix: each task runs in a separate copy of the work environment. At merge time, the cheap tool calls are re-run on the latest state, and model answers whose input did not change are reused. Why it matters: on average 32% faster than a serial run and up to 61% versus existing solutions, with the same correctness (5 benchmarks). These are the authors' own results. This continues the parallel-agents topic (26.11). Next: Pilot, medium effort. Relevant if subagents write to the same environment.

## Details

Reported Dec 10.

## Sources

- [TMerge](https://arxiv.org/abs/2612.14219)
