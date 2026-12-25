# DEVX-127: The experimental advisor in Claude Code turns off in January

## Summary

Starting January 5, 2027, the experimental advisor turns off in the Claude Code CLI, Claude Desktop, and VS Code when you use Claude Code through Anthropic's own API and apps. The advisor lets Claude ask a second, stronger model for advice at key moments. Anthropic says most tasks no longer need that second opinion. If you still want one, ask Claude to use a subagent with the stronger model. To keep the advisor after it turns off, set `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR` to `1` and restart Claude Code. That needs Claude Code 2.1.353 or later. Advisor calls still count toward usage or are billed. Only if you use the advisor today. Otherwise, no. Example: a TypeScript app that launches Claude Code with `/advisor` for hard refactors should either set that variable before January 5 or switch those checks to a subagent.

## Details

Reported Dec 23; a late Dec 21 Claude changelog entry.

## Sources

- [Advisor turns off](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)
