# METH-439: METR's assessment of agent oversight at Anthropic: limit permissions before adding a monitoring model (Adopt as a check)

## Summary

Problem: teams rely on a model that blocks dangerous actions and on monitoring after the fact. Numbers: 861 attack scenarios were run; 15% were blocked, 2% reached a human reviewer, and none was flagged as especially suspicious. The attackers had prior knowledge of the weaknesses. Lesson: narrow permissions first, and only then a monitoring model. Almost all agents in the core system ran as root and could change their own harness. Why it matters: this is an external check with broad internal access. Many of the weaknesses have since been partly fixed. Next: Adopt as a check, medium effort: make sure the agent cannot change its own logs, permissions or monitoring.

## Details

Reported Dec 23.

## Sources

- [METR: Anthropic control assessment](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)
