# METH-283: Codos Argus: 98.36 on EnterpriseRAG-Bench, but read the fine print

## Summary

Getting answers from about 500k company files (Slack, email, tickets, docs, CRM, meetings) without one wrong value. Codos Argus uses a knowledge graph that stores small dated facts with their evidence and joins people, customers and projects into one record, exposed as an MCP server. Vendor numbers, scored by Onyx (who run the benchmark): 98.36 vs 96.20 for the next system, 511,962 docs, 500 questions. Catch: they did not change the engine. They re-ran the questions it scored badly on and sent the better answers — retry-until-right, not a better system. They also say the judge disagrees with itself on some questions. This public benchmark is now nearly maxed out. Treat leaderboard scores as marketing; your own question set is what counts.

## Details

Reported Dec 4 ([blog, Dec 3](https://www.codos.ai/blog/argus-company-brain)). Next step: skip the score, steal the design idea: every fact carries a date and a source, so which version is current can be answered. For: product, architects. See also METH-265 (facts with a valid-from/to date).

## Sources

- [Codos Argus on EnterpriseRAG-Bench](https://www.codos.ai/blog/argus-company-brain)
