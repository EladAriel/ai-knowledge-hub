# EVAL-090: CodeRouteBench: a cheap model is enough for most requests

## Summary

What it is: a benchmark of 2,000 code requests from organizations. Each answer is judged against an answer from a strong reference model, and the automatic judge agreed with human judges in 91.7% of the cases checked. Why it saves: in 89.2% of requests, at least one cheap model gave an acceptable answer. The best learned router saved 46% of the reference model's cost, when 10% of requests were allowed to fall short of the quality bar. A few structured fields describing the task gave the router information at least as good as embeddings of the text. Evidence: benchmark. Limit: single answers were tested, not coding-agent loops. For a coding-agent harness: choose a model by simple fields such as stage, task type and diff size, start with a cheap model, and switch models only between stages.

## Details

From a Dec 30 review on token efficiency. Don't switch models mid-conversation, because of the cache. Related: METH-415 (route bounded worker tasks to cheaper models).

## Source notes

### Benchmark

- CodeRouteBench consists of 2,000 coding requests collected from organizations.
- Each answer is evaluated against the answer of a strong reference model. The automatic judge matched human judges in 91.7% of the checked cases.

### Cost-saving potential

- For 89.2% of requests, at least one cheap model produced an acceptable answer.
- The best learned router saved 46% relative to the reference model's cost when 10% of requests were permitted to miss the quality threshold.
- A small set of structured fields describing the task provided the router with information that was at least as useful as embeddings of the text.

### Evidence and application

- Evidence strength: benchmark.
- The benchmark evaluated single answers, not coding-agent loops.
- **For a coding-agent harness:** Select a model using simple fields such as the current stage, the task type, and the size of the diff. Start with a cheap model, and change models only between stages.

## Sources

- [CodeRouteBench (arXiv)](https://arxiv.org/abs/2612.10245)
