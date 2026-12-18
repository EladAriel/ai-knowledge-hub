# METH-386: Confidently Noncompliant: an agent's confidence is not faithfulness (Adopt)

## Summary

Problem: it's common to flag for review the steps where the agent is "not sure". Finding: under prompt injection, the uncertainty measure (semantic entropy) is at chance level (AUROC 0.49) or worse (0.29). Llama obeyed the injection in about 90% of tasks, and with higher confidence at that. A per-step LLM judge reaches 0.81–0.83, but only when the original request appears in its input. Combining the two mechanisms is worse than the judge alone. Why it matters: a monitor should check the action against what the user asked, not the agent's confidence. The study used small models and one task (hotels). Supporting: a review of 150 guardrail benchmarks shows almost no agreement in rankings (Kendall W=0.10). Recommendation: Adopt, low effort: pass the original request to the judge at every step.

## Details

Reported Dec 17. Supporting point: under prompt injection the agent's uncertainty doesn't predict when it deviates (chance level), and a judge that sees the original request catches it much better; so deviation detection where the reviewer checks against the task contract is in the right direction, and no gate should be built on "the agent is sure of itself".

## Sources

- [Confidently Noncompliant (arXiv 2612.26947)](https://arxiv.org/abs/2612.26947)
- [Review of 150 guardrail benchmarks](https://arxiv.org/abs/2612.26529)
