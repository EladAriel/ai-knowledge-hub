# METH-343: NeptuneMemory (AWS): shared team memory over MCP

## Summary

Every agent session starts from zero and repeats mistakes. Solution: an MCP server that keeps decisions with their reasons, the rules that came from them, and procedures that agents rate after use, all in one graph. AWS says it works with Claude Code, Cursor, Codex and Kiro. AWS says it uses up to 80x fewer tokens than loading markdown files. That's from internal testing, and AWS didn't publish the test details. Limit: storing memories needs an AWS account and a Neptune Analytics graph, about $0.48 an hour for the smallest size. Next: borrow the data model (decision → reason → rule → procedure) for your own memory layer. Who adopts: architects and devs.

## Details

Reported Dec 13. aws/neptune-memory: Apache-2.0, Python, 22 stars; AWS announcement Dec 10.

## Sources

- [aws/neptune-memory (Apache-2.0)](https://github.com/aws/neptune-memory)
- [AWS announcement, Dec 10](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/)
