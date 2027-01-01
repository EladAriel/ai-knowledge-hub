# METH-384: Frames: the prompt cache as a third category of agent context (Pilot)

## Summary

Problem: in long agents, 89.9% of tokens come from the cache ("the hit rate looks great"), but cache writes (9.3% of tokens) are 54–68% of input spend. Solution: a Frame is a fixed prompt prefix, with a name and version (FRAME.md), like a skill. Next to it, a log of cost and resets, and a replay on recorded traffic to price a change before publishing it. Why it matters: the cache hit rate is a misleading metric, and what costs money is rewriting the prefix. The data is from a single developer (206K calls). The stable-prefix idea is known; what's new is the log and the replay. Recommendation: Pilot, low effort: measure spend on cache writes, not only the hit rate.

## Details

From a Dec 17 review. Another Dec 17 review listed Frames as "also worth a look": in one developer's agent logs, 89.9% of input tokens came from the cache, but cache writes, only 9.3% of tokens, were 54–68% of input spend; keeping the start of the prompt stable means real savings; no code released.

Dec 30 update: a Dec 30 review on token efficiency covered the same Frames study, a Google study of production traffic: 206,753 calls in 14,022 sessions, in one developer's environment. 59% of write cost came from a prefix that was still in the cache but that the agent didn't read from it, and only 15% from TTL expiry. Keep-alive pings cost 6.5 times as much as the repeated writes they saved. A one-hour TTL in interactive sessions raised write cost by 31%. A subagent that inherits its parent's history (about 253k tokens instead of about 22k of its own) raised write cost by 16%. Five changes, such as fixing the tool list during a session and removing the pings, cut weekly write cost by about 23% in replay. All these comparisons were made in replay. For a coding-agent harness: measure spending on cache writes by cause, not only the cache hit rate; use a 5-minute TTL without pings, and give each subagent its own short prompt. Next step in that review: add to the harness telemetry a breakdown of cache-write cost in dollars by cause: cold start, prefix change, and a prefix that was cached but not read.

## Source notes

### Dec 30 update: most input cost goes to cache writes

The Google study analyzed production traffic from one developer's working environment: 206,753 calls across 14,022 sessions.

**Findings**

- Cache writes accounted for only 9.3% of prompt tokens, but for 54%–68% of input cost, even though 89.9% of tokens were read from the cache.
- 59% of write cost was caused by a prefix that was still present in the cache but that the agent did not read from it. Only 15% was caused by TTL expiration.
- Keep-alive pings cost 6.5 times as much as the repeated writes that they prevented.
- Using a one-hour TTL in interactive sessions increased write cost by 31%.
- A subagent that inherits its parent's history (about 253k tokens instead of about 22k tokens of its own) increased write cost by 16%.
- Five changes, including keeping the tool list fixed during a session and eliminating the pings, reduced weekly write cost by about 23% in replay.

**Evidence**

- A paper based on production data.
- Limitations: only one working environment was studied, and the comparisons above were performed through replay.

**Recommendations for a coding-agent harness**

- Measure spending on cache writes broken down by cause, rather than measuring only the cache hit rate.
- Use a 5-minute TTL without pings.
- Give each subagent its own short prompt.

**Next step**

- Add a breakdown to harness telemetry showing cache-write cost in dollars by cause: cold start, a change to the prefix, and a prefix that was cached but not read.

## Sources

- [Frames (arXiv 2612.25352)](https://arxiv.org/abs/2612.25352)
