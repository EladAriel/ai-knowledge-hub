# DEVX-122: dorny/paths-filter: path filtering that supports the merge queue

## Summary

An Action that detects which paths changed, and since v4.0.1 (PR #255, March 2026) it also supports the merge_group event. In a repo with several layers, path filtering skips checks unrelated to the change. On merge_group, base and ref are taken from the event itself, after actions/checkout. v4.0.3 adds some-with-excludes and a security fix (GHSA-7hc6-8hq5-9q2m) for multi-line file names (official repo/action). Practical tip: one step at the top of CI, on pull_request and on merge_group, and split jobs by folder. No vendor lock-in.

## Details

Reported Dec 21. Next step: in a repo with several layers, add dorny/paths-filter at the top of CI on both pull_request and merge_group, and split jobs by folder.

## Sources

- [dorny/paths-filter releases](https://github.com/dorny/paths-filter/releases)
- [GHSA-7hc6-8hq5-9q2m](https://github.com/advisories/GHSA-7hc6-8hq5-9q2m)
