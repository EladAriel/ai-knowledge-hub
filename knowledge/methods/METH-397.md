# METH-397: SpannerCG: one shared code graph for coding agents

## Summary

Problem: Google says coding agents spend 40–60% of their turns and tokens just finding code with grep and file reads. Those tokens get re-sent on every later turn. Solution: a platform team indexes each repo once, in CI/CD. The index holds symbols, call paths and cross-repo dependencies in Google Cloud Spanner. Agents like Claude Code and Codex query it over MCP. Numbers: in Google's own A/B tests, agents used up to 50% fewer tokens and made up to 65% fewer tool calls. Savings varied by codebase, language, model and harness. Local option: it runs on one machine with Spanner Omni in Docker, with no Google Cloud project needed. The blog says the local developer edition lasts 90 days. Next: try the local Docker mode on one multi-file repo, and compare tokens and tool calls against plain grep. Who adopts: devs, architects.

## Details

Reported Dec 20 (stage: indexing). Repo: cloudspannerecosystem/spannercg (MIT, 88 stars). The call-edge coverage eval (EVAL-075) goes with it. Caveat: it depends on a vendor database.

Dec 21 update: SpannerCG (Google Cloud) also appeared among the new terms of Dec 21: code-graph indexing and an MCP server for coding agents; per the vendor's claim, up to 50% fewer tokens and 65% fewer tool calls.

## Sources

- [SpannerCG repo (MIT)](https://github.com/cloudspannerecosystem/spannercg)
- [Google Cloud blog, Dec 19](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner)
