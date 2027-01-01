# METH-482: Large-scale conversation analysis (Expedia): extract in advance, don't search at question time (Pilot)

## Summary

Problem: RAG brings text passages but can't count. A question like "how many customers complained about price?" needs a calculation. Solution: a model extracts fixed fields from each conversation into a table in advance. At question time, a data engine computes and the model only phrases. Why it matters: it runs in production on 1.59 million conversations, and 99.2% of the numeric claims were found in the engine's results. The components are known; the value is field experience. Caveats: extraction accuracy itself was not checked, there is no comparison with another method, and median response time is 56 seconds. Next: Pilot: 3-5 fields, with human checking of a sample; medium effort (3/5, 1/5).

## Details

From a Dec 27 review.

## Source notes

### Problem and solution

- **Problem:** RAG retrieves passages of text, but it cannot count. A question such as "How many customers complained about price?" requires a calculation.
- **Solution:** Before any questions are asked, a model extracts a predefined set of fields from every conversation and stores them in a table.
- When a question arrives, a data engine performs the computation, and the model is responsible only for wording the answer.

### Relevance

- The system operates in production over 1.59 million conversations.
- 99.2% of the numeric claims were found in the data engine's results.
- The individual components are familiar; the value of the work lies in its practical, real-world experience.

### Caveats and next step

- The accuracy of the extraction itself was not evaluated.
- There is no comparison against an alternative method.
- The median response time is 56 seconds.
- **Next step:** Pilot with 3–5 fields and have a person check a sample. Medium effort. Ratings: 3/5, 1/5.

## Sources

- [Large-scale conversation analysis (Expedia, arXiv)](https://arxiv.org/abs/2612.40372)
