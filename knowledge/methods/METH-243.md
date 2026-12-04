# METH-243: Antigravity: a custom agent uses 4× quota, and it is not in the release notes

## Summary

The same prompt sent through a custom agent in Antigravity uses four times the quota. This is not in the release notes. A comment quotes a Google maintainer saying it is intentional. A separate report (#1886) claims background safety checks are also missing from /usage; that claim is not yet verified. Recommendation: Adopt as a check. Effort: medium.

## Details

Reported Nov 30. Cost transparency matters: hidden multipliers or unshown background calls take both quota and trust. This continues the Antigravity thread after 13 November (METH-159, METH-168). Next: show the user the cost per request, including background calls and multipliers.

## Sources

- [Antigravity custom agent 4× quota (issue #1890)](https://github.com/google-antigravity/antigravity-cli/issues/1890)
