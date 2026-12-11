# METH-304: Check every new helper for a copy that already exists

## Summary

Agents often write a new helper when a matching one already exists in the repo. The code looks clean, so reviewers approve it. The fix: for every new utility, search the repo for one that does the same job. If you find one, require the agent to merge them before you merge the PR. If you just leave the copy, later agents will treat it as an example and copy it again. A peer-reviewed study (MSR '26) found agent PRs had about 1.87× more repeated code than human PRs, and reviewers still reacted more positively to them (arXiv 2601.21276). GitHub calls this the highest-payoff check in its guide.

## Details

METH-256 already has a go/no-go question about new helpers that already exist; this row is the evidence and the search-before-merge practice. Next: add one line to the agent's done checklist: List each new function and the existing code you searched for it.

## Sources

- [MSR '26: 1.87× more repeated code in agent PRs](https://arxiv.org/abs/2601.21276)
- [GitHub: how to review agent pull requests](https://github.blog/ai-and-ml/generative-ai/agent-pull-requests-are-everywhere-heres-how-to-review-them/)
