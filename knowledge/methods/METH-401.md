# METH-401: What Do Additional Agents Buy?: a single agent vs multi-agent (Adopt as a rule of thumb)

## Summary

Problem: teams build multi-agent systems assuming that splitting roles and contexts improves results. Solution: a controlled comparison (research, automation, code) at the same compute budget: on current models (Sonnet 5, Gemini 3.8 Flash) a tuned single agent matches or beats every multi-agent system, at up to 3x lower cost and latency. Multi-agent helped only on older or weaker models. Why it matters: a clear product rule: max out a single agent first, and add agents only after a proven A/B. Authors' results only. Recurring topic (Nov 26, Dec 16). Next: Adopt (rule of thumb), low effort.

## Details

Reported Dec 18. Earlier items on the same question: METH-131 (one agent vs multi-agent on 13 company procedures) and METH-221 (when parallel subagents really help in code).

## Sources

- [What Do Additional Agents Buy? (arXiv 2612.28759)](https://arxiv.org/abs/2612.28759)
