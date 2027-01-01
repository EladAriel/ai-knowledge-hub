# EVAL-092: Approve independent acceptance checks before work starts

## Summary

Approve independent acceptance checks before work starts and keep them uneditable by agents. Of 21 agent implementations of seven projects, 14 passed their own tests but only 1 passed all hidden tests; peer tests favored the worse version in 9 of 15 pairs.

## Details

From a Dec 31 review. The full review was not available, so this item is based on a partial saved record. The primary source (AgenticOps, a study) adds that teams check the exact version proposed for merging, and that agents can report defects without authority to approve changes. Related: METH-507 (unproven test claims in a PR description).

## Source notes

### Findings

The available record ends before the last sentence is complete.

- Establish independent acceptance checks and approve them before any work begins. Agents should not be able to modify these checks.
- Agents produced 21 implementations covering seven projects. Of these implementations, 14 passed the tests written for them, but only one passed every hidden test.
- Tests written by peer agents preferred the worse of two versions in 9 out of 15 cases (the record cuts off before naming the unit of comparison).

## Sources

- [AgenticOps: Accepting the Work of Coding Agents on Evidence, Not Agreement](https://arxiv.org/abs/2612.45715)
