# METH-420: Hindsight Bank Governance: access rules enforced inside shared agent memory

## Summary

Problem: a tag filter that the app or agent sends with each request is only advice. A bug, or a prompt injection, can drop it. And a filter on search doesn't cover summaries or observations built from many memories. Solution: an admin sets the rules once per memory bank, and Hindsight's server applies them to every operation. Each API key acts for one user or agent and can never widen its access. A memory outside that access returns "not found", so nobody can tell it exists. Observations are built only from memories that have exactly the same audience. A mental model (a saved summary) is only refreshed from memories its creator could read. Caveats: this is a paid enterprise feature that you have to ask Hindsight to turn on. It's a vendor description with no numbers. It's 11 days old but fits the permissions stage. Next: check whether any summary job in your stack merges records from different permission groups. Who adopts: architects, product.

## Details

Reported Dec 21 (stage: permissions/ACL). Related: PIPE-021 (permissions for derived knowledge), TOOL-006 (Hindsight repo).

## Sources

- [Hindsight blog, Dec 10](https://hindsight.ai/blog/bank-governance)
