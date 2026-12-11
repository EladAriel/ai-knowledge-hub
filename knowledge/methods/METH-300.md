# METH-300: Perdura: the model decides, the runtime keeps the state (Pilot)

## Summary

A harness that keeps only a transcript forces the model to reconstruct, at every step, what is true now. That is expensive and brittle. Perdura writes actions as code (CodeAct), and the task state lives in a running program. The model sees only a summary of the state. Against 4 common harnesses it was the most cost-effective (score vs cost) in 7 of 8 setups. Without the state mechanism, cost rises 11–38%. If the run is killed mid-way, it continues from the saved state. These are the authors' results. This was the sixth day in a row the harness came up (Freehand the day before), and crash recovery recurs after 2 December. Recommendation: Pilot. Effort: medium. Effectiveness 4/5, hype 2/5.

## Details

Reported Dec 6. The repo is a source on this row, not a separate TOOL row.

## Sources

- [Perdura (arXiv 2612.05288)](https://arxiv.org/abs/2612.05288)
- [R0k1e/perdura-agent](https://github.com/R0k1e/perdura-agent)
