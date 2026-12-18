# METH-388: Finish all questions before any code (plan-mode grilling)

## Summary

Problem: questions asked in the middle of the build leave old guesses mixed in with new answers. Fix: one block of questions → answers frozen into SPEC.md → then code. If a new question comes up during the build, update SPEC.md first. Why: SWE-Clar tested 100 tasks based on real Upwork jobs. Asking all questions before coding beat mixing them into the build: fully passed tasks 49% vs 26% for one model, 39% vs 13% for another; even so, only 34–54% of the hidden requirements came out. Preprint. This differs from HiL-Bench (Dec 13), which found questions come up mid-run; that was a different setting, these are new projects with a simulated client. Tomorrow: "Ask all your questions before coding, then write my answers into SPEC.md. If a new question comes up mid-build, update SPEC.md first."

## Details

Reported Dec 17 (plan-mode grilling). The review warns that all 3 items are preprints that use simulated users or AI judges, so treat them as early signals. Next steps: put the three Tomorrow lines into a single grilling prompt or skill (list all gaps → ask in one batch → freeze into SPEC.md); try it on your next non-trivial task and count the questions that come up mid-build. The earlier plan-mode grilling row is METH-263.

## Sources

- [SWE-Clar (arXiv 2610.31854)](https://arxiv.org/abs/2610.31854)
