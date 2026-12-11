# METH-209: Claude Ship: agents that take a PR all the way to merge (Pilot)

## Summary

Agents write code quickly, but review, fixes and approvals still stall with people. Claude Ship uses three agents. Code Review checks findings against an agent that tries to refute them. PR Steward fixes CI, conflicts and comments, does not approve or merge, and after every push explains how to undo. Claude Approvals approves according to a policy file in the repo (a kind of smart CODEOWNERS), and the recommendation is to start in observe-only. Why it matters: the pattern itself — approval policy as a file, observe mode, and "how to undo" after every change — fits any product where an agent changes things. The numbers (2x merged PRs, 40% fewer reverts) are a vendor claim only. You can measure independently with CodeReviewBench (METH-204), which checks review tools by what developers actually fixed. The topic has come up before (November 10 and 12). Recommendation: Pilot. Effort: low.

## Details

From the Nov 24 methods digest. Two parts of this pattern are easy to copy into your own agent setup: an observe-then-enforce mode for new gates, and undo instructions after every agent push. Nov 25 update: Claude.dev published a practical shipping guide for the same product, with the `/code-review`, `/ship` and `/steward` commands, GA versus beta status, and a warning that `--fix` during a background review may not be caught by `/rewind` (see DEVX-102).

Dec 9 update: Claude.dev published "Our PRs doubled every 45 days. Here's how code review kept up." (Mohamed Hegazy, Dec 8, 2026). Coding agents opened PRs faster than people could review them, so teams either rubber-stamped them or built up weeks of backlog. Claude Approvals (beta) is a fixed policy that decides for each change whether a human, code review, or another signal must approve it. The trade-off is the upfront work of defining "safe" from real user-impact outcomes, not review comments. A PR needs reapproval only when its intent or shape changes. From June to October the revert rate fell by about two thirds while landed changes grew more than 7x. An AI reviewer alone won't clear the queue if a person still approves everything. Try it only if review is the team's bottleneck. Example: let low-risk changes merge on green checks, and keep human review for auth and payment code.

## Sources

- [Claude Ship](https://claude.com/resources/articles/introducing-claude-ship)
- [Claude.dev: a practical shipping guide](https://claude.dev/blog/the-work-after-you-open-a-pr/)
- [Our PRs doubled every 45 days](https://claude.dev/blog/our-prs-doubled-every-45-days/)
