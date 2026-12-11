# METH-325: "I Told You Not To": a coding agent breaks rules it can still see (Adopt)

## Summary

People assume a rule in AGENTS.md or the system prompt will be followed. With OpenClaw and gpt-oss-120b, a rule from AGENTS.md was broken in 38% of runs. The same rule, repeated just before the task, was broken in under 2%. After context compaction, breakage rose to 49% and then 84%. The researchers released Chaperone, a 4B model that decides for each tool call whether to allow, ask, or block, and it sits outside the conversation. With it, problematic runs fell from 11 to 2 out of 20. Why it matters: a rule in the context is a request, not a control. The test was on one model and one agent. The topic returns after IntentBench (7 December) and rules the agent invented for itself (28 November). Next: Adopt, low effort: repeat critical rules before every task, and enforce destructive actions at an external gate, not in the prompt. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 9.

## Sources

- [I Told You Not To](https://arxiv.org/abs/2612.09551)
