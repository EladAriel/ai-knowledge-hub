# METH-266: Claude's 5-minute prompt cache runs out, and that costs money (Adopt)

## Summary

Data covering 30 days of coding agents: 23.1% of the Claude bill went to rebuilding the cache after developer pauses (Claude's cache lasts 5 minutes). For GPT, whose cache lasts 30 minutes, that was 9.3%. The fix is a keep-alive ping: after about 4.5 minutes with no activity, resend the last request with max_tokens:0, and cap the number of pings by conversation depth. That saves about 8–9% net. Turning on a 1-hour cache from the start actually made most chats cost more (87–89%). This is a cost that does not appear in any price table. The data comes from Requesty, a router vendor. Cost has come up for a third day in a row (30 November and 1 December). Recommendation: Adopt. Effort: low. Effectiveness 4/5, hype 2/5. Next: measure the cache-hit rate by how long the pause lasted.

## Details

Reported Dec 2. DEVX-015 had recommended pinning a 1-hour prompt cache on API-key seats; this data says starting with a 1-hour cache made most chats cost more, and points to keep-alive instead. See the short pointer on DEVX-015.

## Sources

- [Requesty: Claude's 5-minute prompt cache](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)
