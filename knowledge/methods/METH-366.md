# METH-366: cocomem: your coding agent's own history becomes its memory

## Summary

After compaction, Claude Code, Codex and Cursor forget why something was done earlier. Solution: it indexes the session logs already on disk. Search runs locally in SQLite, with no model and nothing to curate. It connects through a skill, hooks or MCP. Numbers (self-reported): 2.4–4.7x more right answers than the agent alone, on LongMemEval and BEAM. Limit: an agent simply told where the logs are gets the same or better accuracy. It just costs about 1.1–2x more per run. With Sonnet, that hinted agent pulls further ahead as the history grows. Why it matters: keeping the raw log as the memory is cheap, and it fits a company brain: keep raw records first, summarize later. Next: run `uv tool install cocomem && cocomem init` on your own sessions, then ask about last week's work. Who adopts: devs.

## Details

Reported Dec 15 (feedback & monitoring). Repo: cocoindex-io/cocomem, Apache-2.0, 23 stars, last push Dec 12. Correction: the Show HN link was originally broken; the working one is Show HN: Log Is the Memory (Dec 14), https://news.ycombinator.com/item?id=50893857. Everything else stands.

## Sources

- [cocomem on GitHub](https://github.com/cocoindex-io/cocomem)
- [Show HN: Log Is the Memory (Dec 14)](https://news.ycombinator.com/item?id=50893857)
