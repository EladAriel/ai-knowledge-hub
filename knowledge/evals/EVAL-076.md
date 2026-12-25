# EVAL-076: Eval: existence-leak probe

## Summary

Under 2 hours (Dec 21). Log in as a user with no access. Ask 20 questions about real restricted topics, like an internal deal or an HR doc, and 20 about made-up topics. Compare the answers, the refusal wording and the number of citations. The goal is that the two sets look the same, so a restricted doc never shows up as "3 matching files are hidden".

## Details

The Dec 21 eval to try (stage: permissions/ACL). Unlike EVAL-047 (cross-user side-path leak test), which looks for restricted content in answers, this checks whether the wording or citations reveal that a restricted doc exists. Related: PIPE-021 (permissions for derived knowledge).

## Sources

- [PIPE-021: Pipeline: permissions for derived knowledge and agent identity](https://github.com/EladAriel/ai-knowledge-hub/blob/main/knowledge/pipelines/PIPE-021.md)
