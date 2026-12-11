# EVAL-057: Eval: revocation-lag test

## Summary

Reported Dec 4. Take away access for 10 user/doc pairs (group removal, or a doc unshared). Every 5 minutes, check whether search, cache, memory and summaries still return that content. Report the worst-case delay per layer. Aim for under your sync interval, and 0 for cache.

## Details

What it catches: a sync that updates the index but leaves a stale hit in cache, memory, or a summary after access was revoked.

Complements the permissions practice in PIPE-049. Related: EVAL-039 checks a permission table and index drift, not how long each layer takes to drop revoked content.

## Sources

- [PIPE-049: permissions/ACL — an agent acting for a user may do only what both allow](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-049.md)
