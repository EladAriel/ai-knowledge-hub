# DEVX-126: Breaking changes before switching to Claude 5.6: structured outputs, thinking, data retention

## Summary

Structured outputs and strict tool use no longer guarantee a schema match. A failed match ends with `schema_enforcement_failed`, or a 400 on Bedrock for now. Yes, check `stop_reason` before you parse the output, and resubmit if it failed. Sonnet 5.6 cannot turn thinking off. Requests that set `thinking.type` to `between_tools` return a 400. Set it to `adaptive` before you switch. Thinking summaries no longer stream on either model. Only if your UI shows those summaries as progress: show a streamed thinking-token count instead. Opus 5.6 keeps data by default. Only if your account uses zero data retention: check that you are allowed to keep it before switching, or requests can fail.

## Details

Reported Dec 22: four Dec 21 Claude changelog entries, grouped here as breaking changes to check before you switch. The launch itself is DEVX-125.

Dec 23 update: a Dec 22 clarification of the Opus 5.6 data retention entry now says Claude Free, Pro, Max, and Ultra, including Claude Code, have no data retention change. Self-serve Claude Platform customers keep Opus 5.6 data for 30 days, and eligible enterprise customers can use zero data retention. This matters only if you call the API with zero data retention; if you use a consumer plan, or Claude Code on one, it doesn't.

## Sources

- [Structured outputs](https://claude.com/changelog/structured-outputs-v2)
- [Thinking always on](https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on)
- [Thinking summaries](https://claude.com/changelog/thinking-summaries-no-longer-stream)
- [Data retention](https://claude.com/changelog/claude-opus-5-6-data-retention)
