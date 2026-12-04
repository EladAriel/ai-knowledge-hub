# METH-267: Agent durability: resume from a conversation snapshot, and check the whole repair plan (Adopt)

## Summary

An agent crashes in the middle of a task, or retries a payment after a timeout and charges the customer twice. Two fixes, now with numbers. (a) Save a snapshot of the conversation, including tool results. With a snapshot, recovery was perfect. Without one, only 78% of TauBench runs and 95% of AppWorld runs succeeded, and they used 22–25% more tokens (arXiv 2612.00477). (b) A guardrail that checks the whole repair plan, not just one call, blocked all 56 double charges in the test, and safe task completion rose from 72.8% to 80.7% (arXiv 2612.00565). These are familiar patterns (checkpointing and idempotency), but the numbers show what it costs to skip them. Recommendation: Adopt. Effort: low to medium. Effectiveness 4/5, hype 1/5.

## Details

Reported Dec 2. See also METH-215 (when an agent "fix" causes harm).

## Sources

- [Measuring Session State Recovery for Crashed LLM Agents](https://arxiv.org/abs/2612.00477)
- [Policy-Constrained Causal Repair](https://arxiv.org/abs/2612.00565)
