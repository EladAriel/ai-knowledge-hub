# DEVX-123: Linear Cloud Coding Agent: from issue to PR from the board

## Summary

A cloud coding agent inside Linear that takes an issue, implements it, runs a preview when there is a dev server, and opens a PR. It closes the loop from the board. The repo's git permissions, CI checks and review requirements still decide what gets in. You can set up automations that pass bugs from Triage to the agent, and connect your own model provider (then model usage is billed by the provider, while cloud run time still uses Linear AI credits) (company report). Practical tip: if the agents' backlog is in Linear, connect a Triage automation only for scoped bugs, and keep CI and branch protection as the only gate before merge.

## Details

Reported Dec 21.

## Sources

- [Linear cloud coding agent](https://linear.app/docs/linear-cloud-coding-agent)
