# METH-309: Reasoning on Demand: call an LLM only when you need to (Pilot)

## Summary

ReAct (the agent rethinks before every step) is expensive. Planning ahead is cheap, but it does not adapt when something changes at runtime. The fix: follow the plan, and call an LLM only when a rule detects a deviation, or before a handoff to another agent that has consequences. It was tested on a production advertising assistant, 400 live queries that experts scored: quality like ReAct, cost about 40% lower, and half the response time. Why it matters: in practice the common failure is an agent that keeps taking steps that are no longer justified, and RoD stops that. The cheap-execution topic returns (ReTrace on 11 November, Partial Routing on 26 November). These are the authors' own results. Next: Pilot, medium effort. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 7. See also METH-126 (ReTrace) and METH-222 (Partial Routing).

## Sources

- [Reasoning on Demand](https://arxiv.org/abs/2612.06883)
