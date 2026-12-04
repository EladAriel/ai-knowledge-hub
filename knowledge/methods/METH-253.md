# METH-253: Multi-agent setups use about 15× the tokens of a chat; split only independent work

## Summary

Anthropic reports that agents use about 4× the tokens of a chat, and a multi-agent setup about 15×, and that this pattern does not fit tasks with shared context or many dependencies. Those figures come from research tasks, not coding. Evidence: company report. Next: run in parallel only work that does not depend on other work; everything else stays in one session.

## Details

This is a different angle from METH-221, which measured coding subagents at up to 3.8× the cost for a 1-to-5-point gain. The practical rule is the same: do not split work that shares context.

## Sources

- [Anthropic: multi-agent token cost](https://www.anthropic.com/engineering/multi-agent-research-system)
