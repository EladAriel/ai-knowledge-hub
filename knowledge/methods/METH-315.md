# METH-315: Routing between models that doesn't break the cache (Pilot)

## Summary

When you move a long conversation from one model to another, you pay again for the whole history, and the saving from routing disappears. The fix: one main model holds the conversation. Judges and reviewers only read and comment, and you switch models only when the task really changed. Inside GitHub this cut model switches from 52% to 37% of turns. Relay-Router puts the cache cost into the decision, and allows only one switch after 3 steps. Why it matters: every product that routes between models pays this price without seeing it. The numbers ($4.13 per task, 95% cache hit) are GitHub's own. The cost-and-cache topic returns (2 December, 7 December). Next: Pilot, medium effort: measure the cache-hit rate before and after each model switch. Effectiveness 4/5, hype 3/5.

## Details

Reported Dec 8. See also METH-266 (Claude's 5-minute prompt cache).

## Sources

- [GitHub Copilot Fusion: routing that keeps the cache](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)
- [Relay-Router](https://arxiv.org/abs/2612.10269)
