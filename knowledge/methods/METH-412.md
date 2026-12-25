# METH-412: Keep AGENTS.md lean: split high-stakes review rules into separate passes

## Summary

Problem: packing dozens of past-bug rules into AGENTS.md or one prompt dilutes model attention, so new rules quietly weaken old ones. Fix: keep core rules short; run recurring high-stakes checks (code pattern + failure mode) as separate passes on the identical diff. Why: reviewing 30,000+ PRs/week, Roblox runs matching rules as isolated parallel checks with repo cross-verification (77% action rate, 15%+ autonomous approvals). Reusing the identical diff lifted prompt-cache hits from 74% to 90% (about 40% lower input cost). Company report, Dec 14. Tomorrow: trim specialized bug rules from CLAUDE.md / .cursor/rules, and run your top 2–3 failure-mode checks as separate review passes on the same diff.

## Details

Reported Dec 18 (processing agent output). Next steps: add the "prove applicability + paste check output" rule (METH-410) to the PR review-fix prompt; move specialized bug rules out of CLAUDE.md / .cursor/rules into a separate focused review pass. Related: DEVX-109 (Rethinking Claude Code best practices: keep CLAUDE.md short).

## Sources

- [Roblox code review agent, part 2](https://about.roblox.com/newsroom/2026/12/part-2-how-we-build-verify-and-scale-the-code-review-agent)
