# METH-389: Point the agent at the gaps it misses (plan-mode grilling)

## Summary

Problem: agents ask about the goal, which you already gave. They skip interface contracts, repo conventions and data rules. Fix: have it list its guesses in those three areas, and say how it will check the change. Why: SWE-RPG ran 163 tasks across 31 repos. Claude Code's plans covered where to edit 79.7% of the time → how 64.5% → constraints and how to check 41.6%. Missed requirements were the main reason for failure in 24.5–46% of runs. Preprint, AI judge that agreed with humans 92% of the time. Tomorrow: "Before planning, list your guesses about interfaces, repo conventions and data rules, and mark the ones only I can confirm. In the plan, say how you'll check the change."

## Details

Reported Dec 17 (plan-mode grilling). See METH-388 for the caveat and next steps.

## Sources

- [SWE-RPG (arXiv 2608.09072)](https://arxiv.org/abs/2608.09072)
