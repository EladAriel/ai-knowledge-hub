# METH-358: ADMIT: showing an answer isn't the same as saving it to memory

## Summary

Agents save guessed in-between answers to memory. Later steps then reuse them as if they were facts. Solution: before saving a value, check that it appears in the text the agent actually read. If it doesn't, the agent rereads once. If it still fails, the user still sees the answer, marked "unverified," but it never goes into memory. Numbers: saved values that didn't appear in the source text went from 13.67% to 0 across 3 agent designs. Limit: the check only matches text, so it shows a value was in the source, not that the value is correct. Why it matters: it's a cheap guard at the point where your agents write to memory. Next: read the 4-step rule at the top of the README. Who adopts: devs.

## Details

Reported Dec 14 (agent/answer layer). Paper: NeurIPS 2026. Code: ShinJM-maker/ADMIT, Apache-2.0, 1 star, last push Nov 7. ADMIT is also listed under new terms (METH-363).

## Sources

- [ADMIT paper (arXiv), NeurIPS 2026](https://arxiv.org/abs/2612.18217)
- [ADMIT code (Apache-2.0)](https://github.com/ShinJM-maker/ADMIT)
