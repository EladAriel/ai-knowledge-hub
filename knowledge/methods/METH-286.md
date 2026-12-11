# METH-286: TagOut: block tools without the agent lying or refusing (Adopt)

## Summary

In limited settings (read-only, a temporary chat), a prompt ban makes the agent refuse innocent requests or call the tool anyway. Hiding the tool makes it promise actions it cannot do. The fix: an allow-list enforced at runtime. The definitions of the blocked tools are removed, and a short notice explains what is not available and how the agent can still help. The authors report zero forbidden calls, zero false promises, and fewer needless refusals. It is a cheap pattern for any product that has permissions or modes. These are the authors' results only, and no code was found. Continues the topic of agent control (CapLite, 13 November). Recommendation: Adopt. Effort: low. Effectiveness 4/5, hype 1/5.

## Details

Reported Dec 4. See also METH-160 (CapLite).

## Sources

- [TagOut](https://arxiv.org/abs/2612.04470)
