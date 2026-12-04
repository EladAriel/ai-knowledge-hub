# METH-250: Claims-to-diff check: drop any PR claim that has no line in the diff

## Summary

Agent PR descriptions sometimes claim work that is not in the diff ("phantom changes"). In a mining study of 23,247 agentic PRs (arXiv 2601.04886), 1.7% had a description that did not match the code, and 45.4% of those mismatches were claims about changes that were not made. Those PRs were accepted 28.3% of the time, versus 80.0% when the description matched, and the merge took 3.5× as long. Evidence: large mining study (correlation). Next: end every PR with a Claim → file:line table, and delete any claim that has no line in the diff.

## Details

A related review of structured formats adds that PRs which stated a plan were less often abandoned after review, and that structured descriptions went with faster reviews (correlation only; arXiv 2601.00753). Next step: add Plan / Claims → file:line / Test that fails before to the PR template. See also METH-256 (the other report formats).

## Sources

- [Claims-to-diff / message-code mismatch (arXiv 2601.04886)](https://arxiv.org/abs/2601.04886)
- [Plan in the PR (arXiv 2601.00753)](https://arxiv.org/abs/2601.00753)
