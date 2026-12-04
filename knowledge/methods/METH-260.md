# METH-260: Cloudflare Clairic: open extraction models for fields in receipts, PDFs and tickets (Pilot)

## Summary

Extracting fields from receipts, PDFs and tickets with a large LLM is slow, expensive and unstable. Clairic is two open models (Apache-2.0), 27B and 9B, that return typed fields with a confidence score and the source span in the text, in under a second (p50). This can replace an expensive LLM read in a document pipeline. The numbers are only from Cloudflare's internal tests; there is no public benchmark. Small, specialized models have come up before (10, 12 and 14 November). Recommendation: Pilot. Effort: medium. Effectiveness 3/5, hype 3/5.

## Details

Reported Dec 1. The repo was not added as a separate TOOL row: the source note is about the method, and the quality numbers are vendor-only.

## Sources

- [Cloudflare Clairic](https://blog.cloudflare.com/open-clairic/)
