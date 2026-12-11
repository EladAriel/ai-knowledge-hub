# METH-294: PrismGuard: runtime guards that use signals, not a verdict (Pilot)

## Summary

Agent monitors lose early user limits when history is compacted, they raise false alerts, and they are slow. PrismGuard keeps a state summary that separates the user's intent from tool output (which cannot rewrite that intent). A 4B model answers fixed safety questions in one pass, without generating text, and deterministic rules decide whether to block. On AgentDojo, attack success fell from 36.6% to 8.3%, with 89% of the useful work kept. A new domain can add a question without retraining. There is no official code, and a reader on X said the state summary takes 6–8 seconds per step. Continues the topic of agent control (CapLite 13 November, TagOut the day before). Recommendation: Pilot for the pattern (fixed questions + rules). Effort: medium. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 5. See also METH-160 and METH-286.

## Sources

- [PrismGuard](https://arxiv.org/abs/2612.06137)
