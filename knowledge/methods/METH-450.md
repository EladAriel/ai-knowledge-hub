# METH-450: ClickHouse Loom: notes that know when their code changed

## Summary

Problem: coding agents keep notes about code that has since changed. Solution: Loom links each note to the function or file it describes, and flags the note when that code changes. It has plugins for Claude Code and Codex. Numbers (their own test): answer quality was 0.84 with Loom vs 0.78 without, at 20% lower model cost, on 24 questions run 3 times each. The cost figure leaves out Loom's own running costs. Caveats: the repo says it is "not an officially supported ClickHouse product"; usage reporting is on by default but can be turned off; the latest release, v1.4.2, is from Dec 3. Next: run Loom Lite on one repo (no Docker needed), change a function and see if its note gets flagged.

## Details

Reported Dec 24; aimed at devs. Repo: ClickHouse/loom (Apache-2.0, 396 stars, commits on Dec 24).

## Sources

- [ClickHouse Loom repo](https://github.com/ClickHouse/loom)
