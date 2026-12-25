# METH-418: TokenEconomizer: drop unused tools and spot failure loops

## Summary

An external controller that doesn't depend on the CLI (tested on Claude Code, Codex and Copilot CLI). It drops schemas of tools the repo doesn't use, and detects failure loops by a normalized error signature. On 277 SWE-Bench tasks in 6 repos it cut the average cost, including cache, by 18.4%–30.9%, with similar success. Tool cleanup alone saved 13.2%–17.7%, because it acts on every turn. In a profile of 60 tasks, 17% of tasks failed and burned 32% of spend. Caveat: repeating the same error signature alone doesn't mean the run failed: 36 of the 50 runs that succeeded also repeated a signature, so the paper recommends redirecting before stopping. Evidence: paper / benchmark. Takeaway for a coding-agent harness: load only the tools the repo really uses, and treat a repeated error line as a signal to redirect, not to stop automatically.

## Details

Reported Dec 20.

## Sources

- [TokenEconomizer (arXiv 2610.22732)](https://arxiv.org/abs/2610.22732)
