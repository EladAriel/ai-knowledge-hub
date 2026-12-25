# METH-457: Separate "may this run?" from "is this how you want it?"

## Summary

Problem: automatic approval saves clicks, but it also removes moments when you would have corrected the direction. Fix: automate permission for safe actions, and keep a short stop for choices about approach or scope. Why it matters: in 88,787 real Claude Code tasks, developers rarely refused. When they typed a reason, 64% of the time it was to redirect the work, and only 5% mentioned danger. 88% of those redirections gave a requirement not stated earlier in the session (large log study, preprint; it did not test this fix). Next: in auto mode, add to the task: "Before the first edit, show your approach and the files you'll touch in 3 lines, then wait for my OK."

## Details

Reported Dec 24 (reports that help you decide faster). One way to apply it: an optional 3-line direction stop before the first edit, separate from permissions.

## Sources

- [Claude Code task interruptions study (arXiv 2612.36092)](https://arxiv.org/abs/2612.36092)
