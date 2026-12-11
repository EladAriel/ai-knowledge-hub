# METH-317: Agents remember, but don't check what they remembered (Pilot)

## Summary

On long tasks, compressing the context prevents forgotten actions, but agents still act on wrong values. They keep trusting a record they wrote themselves even after someone quietly changed it. DejaVuBench: over streams of 6 to 35 million tokens, memory is not reliable, and results vary a lot between runs. Why it matters: this is a security risk (whoever changes the memory steers the agent) and a quality risk. These are the authors' own results. The memory topic returns (4 December, 6 December). Next: Pilot, medium effort: check against the source of truth before every action that changes something. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 8. The Dec 8 source note also mentioned DejaVuBench: results varied a lot between runs, and memory didn't reliably beat just trying again from scratch. It called this a counterweight to yesterday's memory item (METH-299, Hatchery).

## Sources

- [Agents remember, but don't check what they remembered](https://arxiv.org/abs/2612.11030)
- [DejaVuBench](https://arxiv.org/abs/2612.10884)
