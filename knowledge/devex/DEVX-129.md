# DEVX-129: Linear: agents made CI the bottleneck, and what they changed

## Summary

What Linear changed in CI after its test suite grew almost 4x since the start of the year. PR wait time fell from over 6 minutes to a little over 5, and runner time for tests fell by about half. Easy to adopt: the change-detection job's median fell from 26 to 8 seconds, mostly thanks to a narrow checkout or skipping it; caching `node_modules` was slower (about 28 seconds to restore vs about 7.5 for a filtered install); 7 short checks were merged into 2 jobs, saving about 87,000 runner minutes a month (company report). A single developer describes a similar case: median wait rose from 11 to 24 minutes, and fell to 14 after splitting backend tests across two runners and cleaning only the tables the tests filled (practitioner). In practice: measure setup time vs test time before adding shards, and check whether a cache is really faster than a clean install. Next: in the last 5 CI runs, check how much time goes to checkout, install and cache, and remove a cache that is slower than a clean install.

## Details

Reported Dec 24. Related: DEVX-123 (Linear Cloud Coding Agent).

## Sources

- [Linear: CI bottleneck reworked (Sep 21)](https://linear.app/now/ci-bottleneck-reworked)
- [Practitioner: AI agents merging PRs (Dec 15)](https://deepumohan.com/tech/i-let-ai-agents-merge-pull-requests/)
