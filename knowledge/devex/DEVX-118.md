# DEVX-118: Agent Approval Check: N human approvals on every PR with agent commits

## Summary

A composite action inside anthropics/claude-code-action that requires N human approvals on every PR that includes agent commits. It posts a commit status named `agent-approval-check`, counts only users with write permission (the PR author can approve once with `/approve <sha>`), and supports configuring a list of agent identities (emails and logins), so it is model-agnostic. Per the docs, it is the same gate Anthropic runs internally on every agent PR (official repo/action). Practical tip: copy the file to `.github/workflows/`, pin to a SHA instead of `@main`, add the bot identities of Codex and the other agents, and in a single-owner repo lower `required_approvals` from 2 to 1 (to remove it, delete the file). Category: PR review & quality.

## Details

Reported Dec 19. Next step: add a human gate like Agent Approval Check in a repo that receives agent PRs, with `required_approvals: 1` in a single-owner repo and pinning to a SHA.

## Sources

- [agent-approval-check.yml](https://github.com/anthropics/claude-code-action/blob/main/examples/agent-approval-check.yml)
