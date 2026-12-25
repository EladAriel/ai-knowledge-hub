# METH-434: Workhorses / pi-modulator: a runtime layer for cheap coding models (Pilot)

## Summary

Problem: cheap models stop before checking edge cases. 48 of 51 bugs passed the repo's tests. Solution: a Pi plugin with a JSON profile. Guards turn on only on a failure pattern, and at the end there is a self-review in a fresh session. Why it matters: +18.5 points on average. DeepSeek V4.1 Flash rose from 77.4% to 97.6% at $0.62, versus Opus 5.5 at 92.9% for $3.77. Caveats: the rules were improved on the private benchmark, cost is 1.3–2.7x, and much of the gain may come from the self-review. Recurring topic: harness, in the opposite direction to FreeHand. Next: Pilot, low-medium effort.

## Details

Reported Dec 22. Caveat: the plugin is specific to Pi and costs 1.3–2.7x more. Related: METH-293 (FreeHand).

## Sources

- [Workhorses report](https://pathguided.com/reports/workhorses)
- [pi-modulator repo (GPL-3.0)](https://github.com/PathGuided/pi-modulator)
