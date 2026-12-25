# METH-444: Catch failures before the push, not in the merge queue

## Summary

Problem: agents write code faster than CI and merging can absorb it. Fix: run the quick, likely-to-fail checks (lint, types, related tests) inside the agent's session. Leave full builds and full test suites to CI. Why it matters: at Uber, about 15% of PRs now come from its cloud agent. The Monday-peak merge queue went from 10 minutes to 3.5 hours, and CI jobs doubled in a year. In one codebase, checking before the push came with about 20% fewer CI runs per PR, and CI failures fell from 35% to 25% (company report, early data). Next: put one fast check command in `CLAUDE.md` / Cursor rules: "Run this before every push. Try at most 3 fixes, then stop and tell me."

## Details

Reported Dec 23 (managing multiple agents).

## Sources

- [Uber slides, Nov 2026](https://eng.uber.com/slides/portcon/deck.html)
