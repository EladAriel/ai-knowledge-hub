# DEVX-114: Auto mode changes on February 16, 2027: update Claude Code and the Agent SDK

## Summary

From that date, auto mode needs server-side safety checks, and client-side checks stop working. Old clients, scripts, and CI jobs may lose auto mode or fail, sometimes without a clear error. Update Claude Code to 2.1.345 or later, and the Agent SDK to 0.3.345 or later for TypeScript or 0.2.192 or later for Python. On self-hosted runners, also remove `CLAUDE_CODE_AUTO_MODE_SERVER=0`. Yes, if you use auto mode in Claude Code, scripts, or CI: plan the update before February 16. Example: a TypeScript app that runs Claude in CI to review pull requests should move to Agent SDK 0.3.345 or later before that date.

## Details

Reported Dec 19; Claude changelog entry from Dec 18. Related: DEVX-060 (2.1.319: auto mode fails closed without the server check).

## Sources

- [Auto mode changes](https://claude.com/changelog/auto-mode-changes-february-16)
