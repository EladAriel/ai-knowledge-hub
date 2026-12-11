# METH-297: Answers built from records that don't match in time

## Summary

An agent pulls a price from the CRM, a contract from Drive, a status from Jira. Each record is valid, but they come from different dates or versions, so the combined answer is wrong. The fix: a fixed evidence contract. Each record carries when it was true, when it was known, and its version. The agent may only answer when the records fit together in time and every part of the answer has a source. With trusted metadata, 0 unsafe answers in 672 test queries (54.8% fully completed). Models on their own: only 4 of 288 answerable cases met every source rule. Targeted reads cut lookups from 150 to 29. Limits: synthetic histories, no code (arXiv 2612.01400). The model will not enforce this for you. The check has to live in code.

## Details

Reported Dec 6. Next step: add valid_at and version to every chunk you return to the agent. For: architects. See also PIPE-051 and PIPE-005.

## Sources

- [Time-Consistent Evidence Assembly](https://arxiv.org/abs/2612.01400)
