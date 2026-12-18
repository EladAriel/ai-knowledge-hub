# METH-353: Decision models as a gatekeeper for tool calls (Pilot)

## Summary

The problem: how to block a hijacked tool call without blocking legitimate calls, and more cheaply than an LLM judge. Findings (1,135 labeled calls): Gemini Decision 1 is the best, but when it doesn't see the tool results it blocks 6.1% of legitimate calls. JEV 1.14 is the fastest and cheapest, but on the hard set it missed almost half the attacks at the default threshold. Clef costs 2.5x with no accuracy gain. All models miss an attack whose details changed slightly. Why it matters: real numbers for JEV. The threshold needs calibration on your data. Independent research by one author. The decision-model topic recurs (Oct 10, Nov 23, Dec 11). Recommendation: Pilot, medium effort. 4/5, 3/5.

## Details

Reported Dec 13. Earlier decision-model item: METH-346 (Gavel-1).

## Sources

- [Decision models security (Latent Space)](https://latent.space/p/decision-models-security)
