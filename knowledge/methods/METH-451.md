# METH-451: SteerGen: don't just block the agent, show it how to continue (Pilot)

## Summary

Problem: a guardrail blocks a forbidden action, and the agent gets stuck or repeats the same mistake. Solution: policy rules are written as code. Before each action, a check asks whether the task can still be finished within the rules. If not, the agent gets a correction: what is missing and what to do first. Why it matters: up to 18.4 percentage points more completed tasks than the strongest competitor. The feedback alone added 4.8 points on average, and the check takes less than 5 milliseconds per run. Caveats: blocking by rules is not new; the novelty is the corrective feedback. The results are the authors' own, and the code link in the paper returned 404 on Dec 24. Next: Pilot, medium effort (4/5, 1/5).

## Details

Reported Dec 24. One way to apply it: when a harness gate blocks an action, return a 2-line remediation (what is missing and the next step).

## Sources

- [SteerGen (arXiv 2612.39241)](https://arxiv.org/abs/2612.39241)
