# METH-488: Stop agents from updating every PR each time main moves

## Summary

Problem: with an "always be up to date with main" rule, each merge sends every waiting PR back for a new build, and sometimes a new approval. Worst case: 10 waiting PRs → 45 rebuilds; 25 → 300. Fix: update a branch only for a real conflict or an outdated CI setup. Let a merge queue test the PRs together. Why it matters: one team found this rule mostly in its agents' instructions, not in its pipeline. This refines an earlier "rebase after each merge" tip, which only suits a few PRs. Strength: single practitioner plus simple math. GitHub's queue needs an organization-owned repo, and private ones need Enterprise Cloud. Next: search CLAUDE.md, Cursor rules and agent memory for "rebase on main" or "keep up to date", and narrow that rule. No queue? Run the full tests on the combined branches before merging.

## Details

From a Dec 27 review on managing multiple agents. The same guide supports refining a serial merge queue so that a branch is updated only when there is a real conflict or the CI setup is stale.

## Source notes

### Problem

- Under a rule that every branch must always be up to date with main, each merge forces all pending pull requests to run a new build, and sometimes to obtain a new approval.
- In the worst case, 10 pending pull requests result in 45 rebuilds, and 25 result in 300.

### Fix

- Update a branch only if there is an actual conflict or if its CI configuration is out of date.
- Use a merge queue to test the pull requests in combination.

### Relevance and evidence

- One team discovered that this rule existed mainly in the instructions given to its agents, rather than in its CI pipeline.
- This narrows the earlier advice to rebase after every merge, which is appropriate only when there are few pull requests.
- Evidence: a guide from a single practitioner, supported by simple arithmetic.
- GitHub's merge queue requires a repository owned by an organization, and private repositories require Enterprise Cloud.

### Next step

- Look through CLAUDE.md, Cursor rules, and agent memory for phrases such as "rebase on main" or "keep up to date", and restrict the scope of that rule.
- If no merge queue is available, run the complete test suite on the combined branches before merging.

## Sources

- [Merge queues and AI agents (practitioner guide)](https://simonchapman.tech/guides/merge-queues-and-ai-agents/)
- [GitHub merge queue docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue)
