# METH-442: When an agent-written test fails, check the test before the code

## Summary

Problem: agents write their own tests, then "fix" code when those tests fail. Often the test is wrong. Fix: treat the failure as a disagreement, not a diagnosis. Why it matters: across 742 tasks, three Python benchmarks and three models, most failing-test feedback from generated tests was unreliable; in the best case only 31.5% was reliable. Under unreliable feedback, up to 55.6% of fix attempts broke working code. An LLM judge helped little: in its best condition, 67.0% of accepted feedback was still unreliable (preprint). Next: add to `CLAUDE.md` / Cursor rules: "If a test you wrote fails, first show why the test matches the spec. Don't change the code until then."

## Details

Reported Dec 22 (processing agent output).

## Sources

- [Test-execution feedback reliability study (arXiv 2612.33596)](https://arxiv.org/abs/2612.33596)
