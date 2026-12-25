# PIPE-068: Pipeline: agent/answer layer — keep "the document says" separate from "we conclude"

## Summary

The answer-layer angle (Dec 23): keep "the document says" separate from "we conclude". Have the agent name the source, check the claim, and only then conclude.

## Details

In a study on misleading documents (arXiv 2612.34833), 46 of 90 answers from Gemini, Perplexity and ChatGPT gave false claims equal weight or backed them. One added instruction cut that to 0 of 90. Early result: 30 Italian questions, graded by AI, and the authors say the grading may favor the format that instruction produces. This differs from the earlier answer-layer angle on PIPE-060 (put the user's rules in a short "must apply" block) and from the enrichment angle on PIPE-037 (keep what the source said apart from what we concluded when extracting facts). The sabotage-test eval is EVAL-078.

## Sources

- [Study on misleading documents (arXiv, Dec 21)](https://arxiv.org/abs/2612.34833)
