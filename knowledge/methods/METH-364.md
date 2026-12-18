# METH-364: Passing tests ≠ ready to merge

## Summary

Agents keep tests green while leaving a migration half done, hiding coupling behind a thin wrapper, or changing more than you asked. Fix: check each agent PR against 3 gates, in order: Solved (tests pass) → Merge-ready (lint, types and build pass, stays in scope, adds a regression test) → Trustworthy (its report matches what it actually ran). Why: MergeReady-Bench, 900 runs of Claude Code and Codex: 400 solved the task, but only 172 were merge-ready. Even the best agent was merge-ready in all 3 runs on just 6 of 50 tasks. A workflow file plus a read-only reviewer raised merge-ready from 23% → 49%, but cost per run went from $0.32 → $0.84 (only 7 tasks). GoodCodeBench: 51.4% of patches that passed tests still failed maintainability review. Strength: 2 preprints, graded by AI judges. Tomorrow: add one line to your review prompt: "Did every caller move to the new code, or only some? List anything changed beyond the request."

## Details

Reported Dec 14 (processing agent output).

## Sources

- [MergeReady-Bench (arXiv 2612.02506)](https://arxiv.org/abs/2612.02506)
- [GoodCodeBench (arXiv 2612.07307)](https://arxiv.org/abs/2612.07307)
