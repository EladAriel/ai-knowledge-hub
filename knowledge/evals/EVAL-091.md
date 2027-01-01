# EVAL-091: Eval: sort your search failures

## Summary

From the Dec 31 review (about half a day): take 30 failed questions and see where the right evidence is. (1) In the top 50, but not the top 5 → improve reranking. (2) Only among candidates that were cut earlier → keep more candidates. (3) In none of the saved candidates → check whether the evidence exists in your documents. If it does, improve the first search or how you split documents. Start with the largest group.

## Details

From a Dec 31 review (devs, about half a day). Related: PIPE-076 (today's retrieval & reranking practice), EVAL-048 (rerank depth sweep) and PIPE-067 (measure what reaches the model).

## Source notes

### Procedure

This evaluation is for developers and takes about half a day.

Examine 30 failed questions and determine where the correct evidence is located. Each location suggests a different fix:

| Where the correct evidence is found | What to do |
|---|---|
| Within the top 50 results, but outside the top 5 | Improve reranking. |
| Only among candidates that were discarded at an earlier stage | Retain more candidates. |
| Not present in any of the saved candidates | Check whether the evidence exists in your documents. If it does, improve the initial search or the way documents are split. |

Begin with the group that contains the most failures.

## Sources

No public source link is available.
