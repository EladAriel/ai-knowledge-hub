# METH-390: Agents stop after finding one gap: list every unclear point first (plan-mode grilling)

## Summary

Problem: when a request has two or three gaps, the agent asks about one and moves on. Fix: first a numbered list of every unclear point → then one batch of questions, only the ones you alone can answer. Why: ClarifyCodeBench, 6 models: with two gaps, the best model asked both key questions only 8% of the time; Sonnet 4.5 asked 0.29 questions per task, below the number needed; thinking mode didn't help. Preprint, older models. Tomorrow: "List every unclear point in my request, numbered. Then ask only the ones only I can answer, in one batch."

## Details

Reported Dec 17 (plan-mode grilling). Heads-up: Claude Code 2.1.347 (Dec 14) changed plan mode to ask more often when your intent is unclear. If that gets noisy, add: "Ask only if the answer changes the plan." See METH-388 for the caveat and next steps.

## Sources

- [ClarifyCodeBench (arXiv 2607.00711)](https://arxiv.org/abs/2607.00711)
- [Claude Code changelog (2.1.347 plan mode)](https://code.claude.com/docs/en/changelog)
