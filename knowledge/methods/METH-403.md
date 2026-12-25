# METH-403: Self-Induced Livelock in LLM Agent Harnesses: compaction loops that burn tokens (Adopt)

## Summary

Problem: compaction (summarizing history) in a long-running agent removes a file it needs; re-reading it triggers another compaction that removes a different file, an endless loop even without a model mistake. Solution: reproduced in 6 open harnesses (4 got stuck; in Hermes 132M input tokens were burned). A simple progress monitor (checks for new text from an unobserved tool, or a write with a new tool+arguments pair) stopped 48/48 loops with no false stops, and saved 86.8%–99.8% of tokens. Why it matters: a must for any harness with compaction (loop bugs doubled in 2025–2026). Authors' research only (script + validation on GPT-5-mini). Recurring topic: compaction (the day before, Nov 26). Next: Adopt (progress monitor + compaction threshold check), low effort.

## Details

Reported Dec 19.

Dec 23 update: the same numbers were reported again (reproduced in 6 harnesses, including pi and Codex CLI; the external monitor stopped all 48 tested loops, stopped none of 48 normal runs, and passed 86.8%–99.8% fewer tokens in loops). The loops and the monitor were tested mainly with a script standing in for the model, and on a real model slow progress can look like a loop. Suggestion for a coding-agent harness: count compactions since the last real progress (new text from a tool read not seen before, or a write with a new tool-and-arguments pair); a model reply does not reset the counter. Add that counter to the harness telemetry, starting with alerts only; a threshold of 3 is a suggestion, not a number from the paper.

## Sources

- [Self-Induced Livelock (arXiv 2612.29384)](https://arxiv.org/abs/2612.29384)
