# METH-333: Data agents report noise as a finding (Multiplicity Amnesia) (Adopt)

## Summary

A data agent with SQL access tests dozens of subsets, forgets how many tests it ran, and reports the most "impressive" result. In an experiment on a data warehouse with no real signal, agents without help reported a false finding in 18 of 28 sessions. The fix: a log that counts every hypothesis tested and confirms a finding only after correcting for the number of tests (SignalGuard). A "statistician" prompt with correct statistics brought this down to 0/28. The same prompt with the Benjamini-Hochberg correction came out almost as safe and found more real signals. Why it matters: every "ask your data" product is exposed to this. Correcting for multiple tests is an old statistical idea, but here the failure in agents is documented for the first time in a pre-registered study. Next: Adopt, low effort. Add hypothesis counting and a correction before showing an "insight".

## Details

Reported Dec 10.

## Sources

- [Multiplicity Amnesia](https://arxiv.org/abs/2612.15333)
