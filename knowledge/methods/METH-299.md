# METH-299: Hatchery: keep a raw event log, and compress only at question time (Pilot)

## Summary

Agent memory systems (Mem0, graphs) shrink the conversation to facts at write time, and lose information that will matter later. The fix: keep a raw event log that does not change (SQLite, in the Dec 7 source note). The agent itself runs full-text search and read-only SQL on the log only when it needs to. Compression is delayed until the question. On DolphinBench they scored 85.7% at $4.73, versus Mem0 at 70.7% and $96.21. They also lead on LongMemEval V1 (94.6% on S) and on BEAM up to 10M tokens. A "dreaming" wiki on top helped smaller models but added nothing on the strongest ones. These are a vendor post's numbers (Tardigrade); the prompts were tuned on 20 BEAM questions, and some rival scores are self-reported. The Dec 6 digest did not find code; the Dec 7 source note points to a 6-day-old benchmarks repo (23 stars, no license file) and about 600 points on HN. A critique raised on X: a raw log alone does not solve permissions across several users. Memory is a recurring topic (LongMemOS on 4 December, grepmem). Recommendation: Pilot. Effort: low. Effectiveness 4/5, hype 3/5.

## Details

From a Dec 6 review. Next: compare your memory layer with log + SQL on real questions.

Dec 7 update: the source note (feedback & monitoring) adds that the log is saved as-is in SQLite, and that the agent should get a read-only `search_log` + `sql` tool over past sessions and be compared with the current memory on 20 questions. A "dreaming" wiki on top helped smaller models but added nothing on the strongest ones. The source note names a benchmarks repo ([clavia-labs/agent-memory-benchmarks](https://github.com/clavia-labs/agent-memory-benchmarks)): 6 days old, 23 stars, no license file; about 600 points on HN. It is a vendor post (Tardigrade); the prompts were tuned on 20 BEAM questions; some rival scores are self-reported. Mem0's cost is given as $96.21, and LongMemEval as V1, 94.6% on S. Who adopts: architects. Another Dec 7 review skipped Hatchery as already reported the day before.

Dec 8 update: the source note mentioned DejaVuBench (arXiv 2612.10884) as a counterweight to this memory item: over long streams of tasks, results varied a lot between runs, and memory didn't reliably beat just trying again from scratch. Code is promised "soon." Another Dec 8 review paired DejaVuBench with a study that agents keep trusting a record they wrote themselves after someone quietly changed it (METH-317).

Dec 25 update: a review, "Let the agent write code to search its memory" (devs), follows up this raw-logs item with Hatchery post, part 2 (Dec 23). Problem there: raw search results flood the agent's context. Solution: the agent writes small scripts that query the raw logs, and cheap model calls summarize the results before the main model sees them. Numbers: the cheap model Hydrogen rose from 55.6% to 64.4% at about $0.81 per task. Opus 5.5 with normal search got 55.6% at $7.71. Limits: a vendor test on only 15 tasks, run 3 times each. The repo has no license file, so learn from the code but don't copy it. The review says it's a pattern you could try in LangGraph. Next: give one agent a read-only "run code over logs" tool and compare cost and accuracy.

## Source notes

### Dec 25 update: letting the agent write code to search its memory

- Audience: developers.
- **Problem:** Returning raw search results overwhelms the agent's context.
- **Solution:** The agent writes small scripts to query the raw logs. Calls to a cheap model then summarize the results before the main model receives them.
- **Results:** Hydrogen, a cheap model, improved from 55.6% to 64.4%, at roughly $0.81 per task. Opus 5.5 using ordinary search achieved 55.6% at $7.71.
- **Limitations:** This was a vendor test on just 15 tasks, each run 3 times. The repository contains no license file, so the code can be studied but should not be copied.
- **Relevance:** This follows up on the Dec 7 item about raw logs and describes a pattern that could be tried in LangGraph.
- **Next step:** Give one agent a read-only tool that runs code over the logs, and compare cost and accuracy with the current approach.

## Sources

- [Hatchery: the bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)
- [agent-memory-benchmarks repo](https://github.com/clavia-labs/agent-memory-benchmarks)
- [DejaVuBench, a counterweight to the log-memory item](https://arxiv.org/abs/2612.10884)
- [Hatchery: the bitter lesson for agent memory, part 2 (Dec 23)](https://hatchery.build/blog/generating-retrieval-algorithms-at-test-time)
