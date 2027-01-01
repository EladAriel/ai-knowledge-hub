# EVAL-085: Eval: identity-link check

## Summary

Under a day, from the Dec 28 review. (1) Pick 20 entities that were linked across documents. (2) Open the linked sources and count the links that join different things. A correct quote can still pull in the wrong neighbor, so check the link itself.

## Details

From a Dec 28 review. This is different from the Dec 9 quote check, which only asked whether the quote is in the source, and narrower than the Nov 11 merge audit (EVAL-037), which scored the whole matching process. It goes with PIPE-073.

## Source notes

### Procedure

The identity-link check is an evaluation that takes under a day.

1. Select 20 entities that were linked across documents.
2. Open the linked sources and count how many links connect different things.

A correct quote can still bring in the wrong neighboring entity, so the link itself must be checked.

### Relation to earlier tests

- It differs from the Dec 9 quote check, which only asked whether the quote appears in the source.
- It is narrower than the Nov 11 merge audit, which scored the entire matching process.
- An initially drafted tag-agreement test was not used because it duplicates the Oct 24 extraction spot-check.

## Sources

No public source link is available.
