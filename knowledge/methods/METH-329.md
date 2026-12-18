# METH-329: Unhobbling agent harnesses

## Summary

Many agent prompts still carry fixes for gaps newer Claude models no longer have, like "double-check your work" or a reviewer on every step. The fix is to remove that structure and let Claude decide. The trade-off is less scripted control, so re-test with each new model. On a support-desk benchmark, a verification ritual raised cost about 23% and a reviewer on every tool call raised it about 89%, with no accuracy gain. Claude Code also cut over 80% of its system prompt with no measurable loss on coding evals. If you ship agents in Python or TypeScript, leftover rules are likely costing you tokens for nothing. Try it: yes. Run `/claude-api harness-audit` and `/claude-api prompt-audit` on your agent. Example: a TypeScript support agent looks the order up again after every refund because the prompt says to verify. Drop that line, keep one final check, and compare cost and accuracy on your eval set. Replace fixed rules like "avoid comments" with "match the surrounding code's comment density, naming, and idiom." Drop "think out loud" tags and custom think tools, since interleaved thinking covers this.

## Details

From Claude.dev (Lance Martin, Dec 8, 2026).

Dec 12 update: the same article is covered again (Anthropic, Dec 8). Old patches in the harness cost money and do not improve newer models, for example "check again", a reviewer on every step, forced subagents and a token budget that is too small. The fix: remove unnecessary structure, give general tools (SQL, git) instead of narrow tools, and show the model how much time and budget remain. The claude-api skill has harness-audit and prompt-audit commands. Internal support benchmark (44 tickets): a reviewer on every tool call raised cost by 89% with no accuracy gain; forced delegation to a subagent raised cost by 55%; Claude Code cut more than 80% of the system prompt with no drop in results. These are vendor numbers on a toy benchmark, but they line up with HarnessTax (Dec 4) and FreeHand. Recommendation: Adopt, run an audit of the prompts and harness against your eval. Effort: low. Effectiveness 4/5, hype 2/5.

## Sources

- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
