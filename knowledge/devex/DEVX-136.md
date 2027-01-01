# DEVX-136: One PR Readiness check that combines all CI checks

## Summary

Recommendation from the Dec 31 review on managing multiple agents: use one PR Readiness check combining 80+ checks. Only the start of the saved review note is available. Primary source (Kiro, company report): scanning 80+ checks for every pull request is costly, so Kiro added a single PR Readiness check that rolls all CI/CD results into one verdict. It means that every expected CI/CD action has run and passed, because on a new pull request "no failing checks" and "nothing has run yet" look the same. Kiro's prepare-pr skill reads that verdict, fixes real failures, replies with evidence to others, and pushes again; the same verdict tells a human the pull request is ready.

## Details

From a Dec 31 review. The review record itself was cut off at "one PR Readiness check combining 80+ che". The remaining details come from the Kiro article on which the item was based.

## Source notes

### Available excerpt

The available record of the Dec 31 review is incomplete; it ends partway through this item.

1. Try a stronger single model before adding agents. One Opus 5.5 made a training step about 1.9x faster, compared with about 1.4x for four Opus 5 agents (Anthropic Institute, Dec 15, company report).
2. Use one PR Readiness check combining 80+ checks (the recorded text breaks off here).

## Sources

- [Kiro: Keeping a software factory stable at 1,000 PRs a week](https://kiro.dev/blog/software-factory-stability/)
