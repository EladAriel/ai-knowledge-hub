# METH-501: MnemBound: real facts combined into a false event

## Summary

Problem: every search result can be allowed and have a real source. But if results from two customers reach the same prompt, the agent can combine them into an event that never happened. Numbers: this happened in 2,378 of 2,400 answers when the prompt mixed customers, and 0 of 2,400 when search stayed within one customer. Warning prompts barely helped. Limits: the data is fake security logs, built to tempt this mistake, and only two open models were tested. The repo reproduces the results from saved answers without a GPU. Next: make sure each search in MongoDB filters by the current customer before any result reaches the model.

## Details

From a Dec 30 review (architects, devs). Repo: adi271213/mnembound (Apache-2.0). Related: PIPE-003 (permission-aware retrieval).

## Source notes

### Problem and findings

- Audience: architects and developers.
- **Problem:** It is possible for every individual search result to be permitted and to come from a genuine source. However, if a single prompt contains results belonging to two different customers, the agent may merge them into an event that did not occur.
- This occurred in 2,378 out of 2,400 answers when the prompt combined data from different customers.
- It occurred in 0 out of 2,400 answers when search was confined to one customer.
- Adding warnings to the prompt provided very little benefit.

### Limitations and next step

- The evaluation used fabricated security logs designed to encourage this error.
- Only two open models were tested.
- The repository, licensed under Apache-2.0, can reproduce the results from stored answers without requiring a GPU.
- **Next step:** Ensure that every MongoDB search is restricted to the current customer before any results are sent to the model.

## Sources

- [MnemBound paper (arXiv, Dec 29)](https://arxiv.org/abs/2612.46914)
- [MnemBound repo (Apache-2.0)](https://github.com/adi271213/mnembound)
