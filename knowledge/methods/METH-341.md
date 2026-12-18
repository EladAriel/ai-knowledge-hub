# METH-341: Mirabase: one shared place for agents' files and memory

## Summary

An agent's files, knowledge and memory live in separate places and drift out of date. Solution: one engine with versioned files and instant search. Each memory cites the file version and sentence it came from. It works over MCP, REST and Docker. Permissions: each agent gets its own key, limited to the Spaces (shared folders) it needs, with read-only or write roles. The 82% fewer tokens at 96% of the accuracy comes from the vendor's own LoCoMo test. Next: try it locally in Docker. It needs 6 GiB of memory. Who adopts: devs.

## Details

Reported Dec 12. mirabase/mirabase: Apache-2.0, 113 stars, Show HN on Dec 11.

## Sources

- [Mirabase on GitHub (Apache-2.0)](https://github.com/mirabase/mirabase)
- [Show HN on Dec 11](https://news.ycombinator.com/item?id=50849359)
