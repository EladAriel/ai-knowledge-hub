# DEVX-119: CI Doctor in GitHub Agentic Workflows (gh-aw): a structured issue when CI fails

## Summary

A workflow that runs automatically when CI fails, reads the failed jobs' logs and the PR/commit, and opens a structured issue with the root cause and fix steps. The report comes in a fixed format (Summary, Failure details, Evidence, Recommended actions, Prevention) that agents can read easily; a repeat failure comments on the existing issue without flooding; the agent runs read-only with safe-outputs; and it supports Claude Code, Codex, Copilot, Gemini and Pi (GA since Oct 28, 2026) (official repo/action). Practical tip: run `gh aw add-wizard githubnext/agentics/ci-doctor`, point `workflows` at the repo's CI name, and compile with `gh aw compile` (to remove it, delete the `.md` and lock files). Category: CI speed & signal.

## Details

Reported Dec 19. Next step: run a CI Doctor trial on a main branch with the existing coding engine, and check whether the structured issue format shortens CI fixes compared with reading raw logs.

## Sources

- [CI Failure Investigation (gh-aw)](https://github.github.com/gh-aw/gallery/ci-failure-investigation/)
- [GitHub Agentic Workflows GA](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/)
