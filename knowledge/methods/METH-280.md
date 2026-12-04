# METH-280: Agents working on different files still clash at merge time

## Summary

You give each agent its own files, but their PRs still conflict when you merge. The fix: before merging, do a test merge of each pair of open agent branches. Merge the clean ones first, then rebase or re-run the ones that clash. One study looked at 33,596 agent PRs. When two different agents had PRs open at the same time, 41.7% of the pairs hit a merge conflict, against 19.8% for two PRs from the same agent. A follow-up study found that 47.3% of the conflicts happened even though the PRs changed different files. A test merge takes about 0.02 seconds, so check every pair. Strength: two studies on arXiv, not peer reviewed (arXiv 2607.04697 and 2610.04779).

## Details

Next: before merging Cursor or Claude Code worktree branches, run `git merge-tree --write-tree main \<branch>` for each pair. This test merge changes no files.

## Sources

- [Merge conflicts between concurrent agent PRs](https://arxiv.org/abs/2607.04697)
- [Follow-up: 47.3% of conflicts were on different files](https://arxiv.org/abs/2610.04779)
