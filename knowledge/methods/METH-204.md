# METH-204: CodeReviewBench: measure review comments by what the user actually did (Adopt the method)

## Summary

Code-review benchmarks rely on outside labelers and on a fixed set of problems. CodeReviewBench counts a bot comment as useful if the developer applied it. The data is mined every day from GitHub events: more than 500,000 PRs and 18 tools, and the ranking matched hand labels. Why it matters: this is a pattern you can copy for any AI product, namely measure suggestions by a user's action, not by an LLM-judge. The idea of revealed preference is not new, but the application here is at a large scale. Eval completeness keeps coming up as a theme. Recommendation: Adopt-method. Effort: low. arXiv 2611.26942.

## Details

From the Nov 23 methods digest. Nov 30 update: the same revealed-preference idea shows up in the field. Uber's uReview marked 75% of comments as useful (field study). Cursor reports that Bugbot's resolution rate rose from 52% to 78% (vendor measurement). The practical filter is to publish only high-confidence comments, then measure how many were treated by merge.

## Sources

- [CodeReviewBench](https://arxiv.org/abs/2611.26942)
- [Uber uReview: 75% of comments marked useful](https://www.uber.com/us/en/blog/ureview/)
- [Cursor Bugbot: resolution rate 52% to 78%](https://cursor.com/blog/bugbot-learning)
