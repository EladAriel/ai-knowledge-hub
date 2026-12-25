# METH-416: Treat human approvals as a finite attention budget

## Summary

Problem: prompting for approval on every borderline action feels safer, but fatigue turns you into a rubber stamp. Fix: auto-allow routine safe commands, hard-block clear hazards, and escalate only on real boundaries or repeated blocks (e.g., 3 consecutive denials). Why: Anthropic found Claude Code users approve 93% of manual prompts anyway; their auto-mode classifier holds false positives to 0.4% (17% false negatives on real overeager actions) and escalates after 3 consecutive denials (company report). A separate study of 125 labeled actions found moderate reviewer agreement on risk (κ = 0.52) and modeled an inverted-U where over-escalating lowers safety (preprint, modeling result). Tomorrow: audit your Claude Code / Cursor allowlist once; auto-allow repetitive safe commands so your attention stays sharp for real escalations.

## Details

Reported Dec 20 (structured formats and escalation signals). Related: DEVX-076 (/fewer-permission-prompts).

## Sources

- [Anthropic auto mode](https://www.anthropic.com/research/claude-code-auto-mode)
- [Approval-load study (arXiv 2606.08919)](https://arxiv.org/abs/2606.08919)
