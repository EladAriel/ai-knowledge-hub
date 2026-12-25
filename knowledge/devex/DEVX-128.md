# DEVX-128: GitHub issue statuses and repository boards (public preview): the board moves with the linked PR

## Summary

A built-in status on every issue (Backlog, Todo, In progress, In review, Done) and a repo-level board without setting up a GitHub Project. The board moves by the linked PR, not by what the agent reports: linking a draft PR moves the issue to In progress; marking the draft PR Ready for review, or linking an open PR, moves it to In review. From Dec 21: a `Draft` status for an issue not yet ready for work, a Merge status field (Merge conflicts, Awaiting approval, Ready to merge), and a blocked-issue mark on board cards (company report). In practice: ask every agent to open a draft PR early with `Closes #N`; the board moves by itself, with no YAML and no model dependency. Still in preview and may change. Next: try a repo board on a few issues: `Draft` until the task is defined, then a draft PR with `Closes #N`.

## Details

Reported Dec 24. Related: METH-086 (Agent Board / Board Keeper).

## Sources

- [Issue statuses and repository boards, public preview (Nov 23)](https://blog.github.com/changelog/2026-11-23-issue-statuses-and-repository-boards-are-in-public-preview/)
- [Draft issue status update (Dec 21)](https://blog.github.com/changelog/2026-12-21-issue-timeline-preview-on-by-default-and-draft-issue-status/)
- [About issue statuses (docs)](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses)
