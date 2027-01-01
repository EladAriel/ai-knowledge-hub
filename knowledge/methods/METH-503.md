# METH-503: AWS Support: routing among more than 1,200 agents without training (Pilot)

## Summary

Problem: when there are hundreds of tools or subagents, they can't all fit in the prompt. It is expensive, slow and less accurate. Solution: 3 stages with off-the-shelf models: semantic search → reranking → the model chooses from a short list. Why it matters: on production data, Haiku 4.5 reached the level of Opus 4.8 at about 10% of the cost. On a public benchmark of more than 9,700 agents, the method reached the level of a trained model. Caveat: this is a known method for tool selection, and the production data is internal. Tool and skill selection also appeared yesterday with SkillMonitor. Next: Pilot, low-to-medium effort (4/5, hype 2/5).

## Details

From a Dec 30 review (AWS Support). Related: METH-308 (finding the right tool among thousands of MCP tools) and METH-496 (SkillMonitor).

## Source notes

### Problem and solution

- **Problem:** When hundreds of tools or subagents are available, they cannot all be included in the prompt. Doing so is costly, slow, and less accurate.
- **Solution:** Use three stages with ready-made models:
  1. Semantic search.
  2. Reranking.
  3. Selection by the model from a short list.

### Findings

- On production data, Haiku 4.5 matched the performance of Opus 4.8 at approximately 10% of the cost.
- On a public benchmark containing more than 9,700 agents, the method matched a trained model.

### Caveats and next step

- This is an established approach to tool selection, and the production data is internal.
- Selection of tools and skills was also discussed the previous day in connection with SkillMonitor.
- **Next step:** Pilot, low to medium effort. Ratings: 4/5; hype 2/5.

## Sources

- [Training-free routing among 1,200+ agents, AWS Support (arXiv)](https://arxiv.org/abs/2612.45484)
