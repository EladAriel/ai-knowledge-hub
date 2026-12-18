# METH-352: PostHog attack: LLM logs are a key vault (Adopt)

## Summary

What happened: a bug in their MCP server led to SQL injection in an old endpoint, and to the theft of 329 AI-provider API keys. Where the keys were: not in a vault. They sat as plaintext inside traces, chats and SQL queries that users pasted. Why it matters: any monitoring system that stores full prompts also stores secrets. An MCP server is also an entry door to the internal network. This continues the agent-security run (Nov 22, Nov 28–29, Dec 11). Recommendation: Adopt, low-medium effort: strip keys at ingestion, and isolate the MCP server from internal services. 5/5, 2/5.

## Details

Reported Dec 13. Related follow-up: automatic secret scrubbing before saving agent logs.

## Sources

- [PostHog attack, Dec 2026](https://posthog.com/blog/posthog-attack-dec-2026)
