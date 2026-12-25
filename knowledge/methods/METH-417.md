# METH-417: Where the Tokens Go: 4 silent prompt-cache bugs in a coding-agent harness

## Summary

A study of 504 multi-turn production coding-agent sessions that maps 4 harness faults that make you pay again for context already paid for: changing effort at the request level, changing the tool list mid-session, updating the instruction file inside the system prompt, and a tail that doesn't enter the cache. After fixing the bugs, a deterministic digest of test output (over 1,500 characters, capped at 8,000 characters) and fewer calls, the cost of a 12-turn session fell 51% on Opus 5.5 ($6.70 → $3.28) and 28% on Sonnet 5.5 ($2.22 → $1.59), and every turn passed the tests. Two numbers in every usage report expose the bugs: a drop in `cache_read` on the first call of a turn compared with the previous prompt (bugs 1–3), and high fresh input (the tail). Evidence: paper + production benchmark. Takeaway for a coding-agent harness: fix the system prompt, tool list and effort at the start of each session, and flag any turn where `cache_read` drops or fresh input jumps.

## Details

Reported Dec 20. Next steps: (1) a per-turn cache check: log `cache_read` of the first call against the previous prompt size, and fresh input, and alert on a drop or a jump; (2) a deterministic digest for test output: shorten test output longer than 1,500 characters without an LLM, capped at 8,000 characters, and measure the dollar cost per successful task before and after.

## Sources

- [Where the Tokens Go (arXiv 2612.11850)](https://arxiv.org/abs/2612.11850)
