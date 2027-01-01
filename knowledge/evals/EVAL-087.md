# EVAL-087: ProvGauge: check whether memory really beats plain search

## Summary

Problem: a memory system can look better because of easy test questions, bad grading or an uneven token budget. Solution: ProvGauge tests whether the model can answer without documents, checks the graders and answer key, and compares systems at the same token cost. Numbers: on 400 LoCoMo questions, Mem0 was 14–16 points more accurate than plain search with the same evidence budget. When plain search also got the token budget Mem0 spent building its memory, plain search led by 6–7 points. Limits: early development. The result depends on how often the memory is reused. Half or more of the answer-key errors it flagged on real data were false alarms. Next: run the offline demo, which needs no key.

## Details

From a Dec 29 review (architects, devs). Repo: ProvSight/ProvGauge (Apache-2.0). Related: METH-435 (Rashomon Recall: which memory system wins depends on the benchmark).

## Source notes

### Problem and approach

- Intended audience: architects and developers.
- Comparing memory systems with ordinary search can be misleading when the test questions are easy, the grading is poor, or the systems receive different token budgets.
- ProvGauge addresses this by checking three things: whether the model can answer without any documents, whether the graders and the answer key are sound, and how the systems compare when given the same token cost.
- The repository is released under Apache-2.0.

### Results

- Across 400 LoCoMo questions with an equal evidence budget, Mem0 outperformed plain search by 14–16 accuracy points.
- When plain search was also credited with the tokens that Mem0 used to build its memory, plain search came out ahead by 6–7 points.

### Limitations and next step

- ProvGauge is in early development.
- The outcome depends on how frequently the memory is reused.
- On real data, at least half of the answer-key errors flagged by the tool were false alarms.
- **Next step:** Try the offline demo, which does not require an API key.

## Sources

- [ProvGauge paper (arXiv, Dec 27)](https://arxiv.org/abs/2612.43880)
- [ProvGauge repo (Apache-2.0)](https://github.com/ProvSight/ProvGauge)
