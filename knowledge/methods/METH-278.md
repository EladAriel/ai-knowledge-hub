# METH-278: ext: the agent writes a harness policy, and a verifier proves it first (Watch)

## Summary

A harness often makes fixed decisions that do not fit every task, for example compacting in the middle of an investigation. An agent that changes the harness itself is risky. UT Austin's ext ("Agent Harnesses Need Their eBPF") lets the agent write a policy (compaction, budget, stop) through constrained hooks, and a Z3 verifier proves that the policy meets the rules before it is loaded. The authors report 0 violations in more than 550 runs, and +12 percentage points on tests at 0.85× cost. The code has not been released (waitlist), so these are claims only. 118 points on HN. Compaction and agent control have come up before (16 October, 14 and 15 November). Recommendation: Watch. Effort: low.

## Details

Reported Dec 3.

## Sources

- [ext: Agent Harnesses Need Their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/)
