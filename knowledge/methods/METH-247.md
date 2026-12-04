# METH-247: Evidence and ownership in AI PRs: reviewers want proof and a named person, not a plausible diff

## Summary

The same 239 practitioners, asked about human-authored and AI-authored PRs side by side (arXiv 2610.21144): 64.9% reported lower initial trust in AI PRs. They leaned less on the author's track record and more on the expertise of the person who prompted the agent, and on a bounded change size. 61.1% said AI PRs need more evidence. The share who would block approval while uncertainty remained rose from 19.4% (human PRs) to 43.9% (AI PRs). Unclear ownership was more likely to pause an AI PR review (29.3% vs 14.6%). Evidence: survey.

## Details

Checked against the paper. The authors frame AI PR review as an evidence-and-ownership problem, not only a correctness check. Next: in the PR, separate what the agent claimed from what a person verified, and name the owner before approval. See also METH-246 (reviewability debt).

## Sources

- [Plausible Is Not Enough: trust and evidence in AI PRs](https://arxiv.org/abs/2610.21144)
