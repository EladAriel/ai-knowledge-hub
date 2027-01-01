# METH-471: Read the AI reviewer's concerns, not its verdict

## Summary

Problem: an AI reviewer can spot a bug, mention it, and still approve the PR. Fix: treat "approved, with a concern" as an open question. Pick the review model by the mistake you can afford. Why it matters: 20 reviewer setups checked the same 90 agent-written patches in Claude Code and Cursor. Claude Opus 5.5 (medium effort) approved 23 of 51 wrong patches. In 16 of those 23, it had named a specific concern. Gemini 4 Neon approved only 5 of 51, but rejected 13 of 39 correct patches. High effort was not shown to beat medium for Opus. Medium cost about 20% less. Caveats: preprint, one Python project. Some "wrong" patches failed tests the issue may not have required. GLM was not tested. Try: add to your review prompt: "If you approve but have a functional concern, list it first as OPEN, with the input that would break it."

## Details

From a Dec 26 review on processing agent output.

## Source notes

### Problem and fix

- **Problem:** An AI reviewer may find a bug and mention it, while still approving the pull request.
- **Fix:** Consider an approval that includes a concern to be an unresolved question. Choose the reviewing model based on which type of error you can tolerate.

### Findings

- 20 reviewer configurations examined the same 90 patches, written by agents in Claude Code and Cursor.
- Claude Opus 5.5 at medium effort approved 23 out of 51 incorrect patches. In 16 of those 23 cases, it had identified a specific concern.
- Gemini 4 Neon approved only 5 out of 51 incorrect patches, but it rejected 13 out of 39 correct patches.
- For Opus, high effort was not demonstrated to be better than medium effort. Medium effort cost approximately 20% less.

### Caveats and prompt to try

- The evidence is a preprint covering a single Python project.
- Some patches classified as incorrect failed tests that may not have been required by the issue.
- GLM was not included in the test.
- Add this instruction to your review prompt:

> If you approve but have a functional concern, list it first as OPEN, with the input that would break it.

## Sources

- [More Effort or a Different Model? How AI Code Reviewers Handle Plausible-but-Wrong Patches](https://arxiv.org/abs/2611.33639)
