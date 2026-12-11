# METH-299: Hatchery: keep a raw event log, and compress only at question time (Pilot)

## Summary

Agent memory systems (Mem0, graphs) shrink the conversation to facts at write time, and lose information that will matter later. The fix: keep a raw event log that does not change (SQLite, in the Dec 7 source note). The agent itself runs full-text search and read-only SQL on the log only when it needs to. Compression is delayed until the question. On DolphinBench they scored 85.7% at $4.73, versus Mem0 at 70.7% and $96.21. They also lead on LongMemEval V1 (94.6% on S) and on BEAM up to 10M tokens. A "dreaming" wiki on top helped smaller models but added nothing on the strongest ones. These are a vendor post's numbers (Tardigrade); the prompts were tuned on 20 BEAM questions, and some rival scores are self-reported. The Dec 6 digest did not find code; the Dec 7 source note points to a 6-day-old benchmarks repo (23 stars, no license file) and about 600 points on HN. A critique raised on X: a raw log alone does not solve permissions across several users. Memory is a recurring topic (LongMemOS on 4 December, grepmem). Recommendation: Pilot. Effort: low. Effectiveness 4/5, hype 3/5.

## Details

Reported Dec 6. Next: compare your memory layer with log + SQL on real questions.

Dec 7 update: the source note (feedback & monitoring) adds that the log is saved as-is in SQLite, and that the agent should get a read-only `search_log` + `sql` tool over past sessions and be compared with the current memory on 20 questions. A "dreaming" wiki on top helped smaller models but added nothing on the strongest ones. The source note names a benchmarks repo ([clavia-labs/agent-memory-benchmarks](https://github.com/clavia-labs/agent-memory-benchmarks)): 6 days old, 23 stars, no license file; about 600 points on HN. It is a vendor post (Tardigrade); the prompts were tuned on 20 BEAM questions; some rival scores are self-reported. Mem0's cost is given as $96.21, and LongMemEval as V1, 94.6% on S. Who adopts: architects. The Dec 7 methods digest filtered Hatchery as already reported yesterday.

Dec 8 update: the source note mentioned DejaVuBench (arXiv 2612.10884) as a counterweight to this memory item: over long streams of tasks, results varied a lot between runs, and memory didn't reliably beat just trying again from scratch. Code is promised "soon." The Dec 8 methods digest paired DejaVuBench with a study that agents keep trusting a record they wrote themselves after someone quietly changed it (METH-317).

## Sources

- [Hatchery: the bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)
- [agent-memory-benchmarks repo](https://github.com/clavia-labs/agent-memory-benchmarks)
- [DejaVuBench, a counterweight to the log-memory item](https://arxiv.org/abs/2612.10884)
