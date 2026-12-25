# DEVX-130: Do agents weaken tests? Less than people think (honest-ci)

## Summary

A check of 2,717 public PRs (1,598 by agents, 1,119 by people) with honest-ci, a deterministic Action that flags tests that were deleted, skipped or weakened. It helps calibrate the gate: a material test change in 8.4% of agent PRs vs 10.4% of human PRs; weakening without explanation in 0.3% vs 0.5%. The checks would stop about 1 in 10 PRs, and only about 1 in 25 of the stopped ones was really a problem (practitioner). Caveats: the author is also the tool's developer and the only labeler; the repo has 4 stars, not 0. The tool is free on public repos and on a personal account's private repo where only the owner opens PRs; on a team's private repo it is paid after a 14-day trial. In practice: show test changes as a review warning, not a required check. In a one-person repo you can't approve your own PR, and a required gate would get stuck.

## Details

Reported Dec 24. Related: METH-271 (review every change to your checks).

## Sources

- [Coding agents weaken tests (honest-ci study)](https://honest-ci.dev/articles/coding-agents-weaken-tests)
- [honest-ci repo](https://github.com/ChrisShips/honest-ci)
