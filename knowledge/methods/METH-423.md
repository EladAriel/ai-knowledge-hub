# METH-423: Versioned Memory (Tencent): keep old memory searchable and linked to what replaced it (Pilot)

## Summary

Problem: an agent that deletes old information loses identifiers the user still mentions ("account A"), but plain keeping makes it recommend information that has already expired. Solution: asynchronous background writes with a decision model (MemJev) that tells an addition ("also B") from a replacement ("B instead of A"). The old record stays searchable and is linked to the record that replaces it, with a timestamp and a source quote. Why it matters: in a two-week production A/B test (200 returning accounts per arm), answers based on outdated information fell from 11.4% to 2.3%, and satisfaction rose from 64.2% to 72.8%. Memory reads took 38ms at the median (92ms at p95). This is one Chinese-language service, and the production code was not published. Recurring topics: memory reliability and decision models (after Dec 18). Next: Pilot, medium effort.

## Details

Reported Dec 21. Related: METH-393 (the Monotonic Retrieval Paradox).

Dec 22 update (stage: retrieval & reranking): the same paper was reported again as "Memory that knows when a fact was replaced", with the same A/B numbers (outdated-info replies 11.4% to 2.3%, satisfactory replies 64.2% to 72.8%, 38 ms median memory reads). The memhub repo (Apache-2.0, 17 stars) links the paper, but the paper itself doesn't name memhub. Next: add "replaced by" links to your memory records, and keep old facts searchable.

## Sources

- [Versioned Memory (arXiv 2612.30884)](https://arxiv.org/abs/2612.30884)
- [memhub repo (Apache-2.0)](https://github.com/shibing624/memhub)
