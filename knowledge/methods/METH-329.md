# METH-329: Unhobbling agent harnesses

## Summary

Many agent prompts still carry fixes for gaps newer Claude models no longer have, like "double-check your work" or a reviewer on every step. The fix is to remove that structure and let Claude decide. The trade-off is less scripted control, so re-test with each new model. On a support-desk benchmark, a verification ritual raised cost about 23% and a reviewer on every tool call raised it about 89%, with no accuracy gain. Claude Code also cut over 80% of its system prompt with no measurable loss on coding evals. If you ship agents in Python or TypeScript, leftover rules are likely costing you tokens for nothing. Try it: yes. Run `/claude-api harness-audit` and `/claude-api prompt-audit` on your agent. Example: a TypeScript support agent looks the order up again after every refund because the prompt says to verify. Drop that line, keep one final check, and compare cost and accuracy on your eval set. Replace fixed rules like "avoid comments" with "match the surrounding code's comment density, naming, and idiom." Drop "think out loud" tags and custom think tools, since interleaved thinking covers this.

## Details

From Claude.dev (Lance Martin, Dec 8, 2026).

## Sources

- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
