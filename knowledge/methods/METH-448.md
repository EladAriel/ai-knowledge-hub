# METH-448: GitHub's Qubot learns between requests: a nightly query library and a weekly failure-fix PR

## Summary

Problem: useful know-how sat in old queries and session logs that nobody read. Solution: two background jobs. Nightly: turns good past queries into a searchable library, with a plain description of what each one answers. Weekly: finds failures that keep repeating in session logs and opens one pull request with a fix. Numbers: the nightly library raised accuracy on hard questions by about 20 points. That is GitHub's own offline test, and no code was shared. The weekly job has no score. Next: list the 3 errors that repeated most in last week's logs.

## Details

Reported Dec 24; aimed at product and architects. Your own agents' logs can feed the same loop. METH-449 is the main risk if you copy this: saved lessons can fail silently when a rule changes.

## Sources

- [Qubot season two (GitHub blog, Dec 22)](https://github.blog/ai-and-ml/github-copilot/qubot-season-two-how-githubs-in-house-analytics-agent-learned-to-dream/)
