# METH-251: Test-first review is a trade-off, not a clean win

## Summary

A controlled experiment with 93 developers (Spadini et al., ICSE 2019) had reviewers read the tests first, as a spec, and only then the production code. They found the same rate of production bugs, more bugs in the tests, and fewer maintainability issues. That is a trade-off, not a strict improvement. Evidence: controlled study. This is especially relevant because phantom changes (METH-250) were most common in Test PRs and Bug-fix PRs.

## Details

Next: add a "Tests to read first" section to the PR template, with the new test files and assertions listed.

## Sources

- [Spadini et al., ICSE 2019: test-first review](https://doi.org/10.1109/icse.2019.00110)
