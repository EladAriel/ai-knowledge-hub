# METH-298: Answer, check, ask, or refuse? A freshness check matters most

## Summary

Agents act on facts that were checked earlier but are now out of date. The fix: a checklist step before acting — is the evidence still fresh, is anything missing, is it risky? Then answer, re-check, ask the user, or refuse. Qwen2.5-32B got 95.1% paired accuracy. Dropping only the freshness question cost 18.1 points. But small models (3B/7B) took more unsafe actions with the checklist, and on stale-only cases the 32B was right just 58.3% of the time. Labels are the author's own (arXiv 2612.05236). Freshness is the part of the gate that pays off. Don't hand this gate to a small model.

## Details

Reported Dec 6. For: devs. See also PIPE-051, EVAL-059 and METH-175.

## Sources

- [Risk-aware act/verify/ask/abstain](https://arxiv.org/abs/2612.05236)
