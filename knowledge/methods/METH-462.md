# METH-462: Auth2State: default memory saves too much

## Summary

Problem: a user says "don't keep this" or "only until Friday", and memory keeps it anyway. Solution: make keep, skip or expire an explicit decision before saving. Numbers: across 9 models, Mem0's default saving scored 37–57 points lower on privacy than the same model's explicit decisions. LangMem: clear memory instructions cut its gap from about 42 to 15 points, but it also kept less of what it was allowed to keep. Limits: synthetic users only, and no code is linked. Next: check whether your agent's memory has a "should I save this?" step.

## Details

From a Dec 26 review (architects, product).

## Source notes

### Problem and solution

- Audience: architects and product teams.
- **Problem:** A user may request "don't keep this" or "only until Friday", yet the agent's memory stores the information regardless.
- **Solution:** Before saving anything, explicitly decide whether to keep it, skip it, or set it to expire.

### Findings

- Across 9 models, Mem0's default saving behavior scored 37–57 points lower on privacy than the explicit retention decisions made by the same model.
- For LangMem, giving clear instructions about memory reduced the gap from roughly 42 points to 15 points. However, LangMem then also retained less of the information that it was permitted to retain.

### Limitations and next step

- Only synthetic users were used, and no code is linked.
- **Next step:** Check whether your agent's memory includes a step that asks whether the information should be saved.

## Sources

- [Auth2State paper (arXiv, Dec 24)](https://arxiv.org/abs/2612.40465)
