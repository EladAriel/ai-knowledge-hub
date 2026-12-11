# METH-305: Handoff notes: what was tested matters more than the format

## Summary

When a new agent picks up half-finished work, it spends most of its effort working out what was already done. The fix: make the handoff note include what changed and why, the last test command and its result, what failed, and the next step. Tell the agent taking over to treat the note as claims to check, not facts. In a preprint study (2,172 takeover runs), agents that got a note or log took 20–59% fewer steps and used 42–63% fewer tokens than agents that saw only the repo. The biggest savings came right after a failed test. A fixed note template did no better than a free-form summary (arXiv 2606.02875). Caveats: it used small open models and has not been peer-reviewed.

## Details

Complements METH-277 (invest in structure and verification, not in polishing the handoff format) and METH-256 (I-PASS handoff block). Next: when a session ends early, ask for a 5-line note: Changed and why / Last test and its result / What failed / Next step / Still unsure.

## Sources

- [Handoff notes: tested content beats template format](https://arxiv.org/abs/2606.02875)
