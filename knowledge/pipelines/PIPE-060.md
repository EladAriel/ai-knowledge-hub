# PIPE-060: Pipeline: agent/answer layer — put the user's rules in a short "must apply" block

## Summary

The answer-layer angle (Dec 14): put the user's known rules and preferences in a short "must apply" block at the top of the answer prompt. Don't leave them mixed in with other retrieved memories.

## Details

Why: in a study of 16 memory systems and 1,000 preferences, the best memory agent applied only about two-thirds of the preferences it recalled. When the preference was stated explicitly, the model applied nearly 9 in 10. Source: In Sight, But Out of Mind (arXiv 2607.29433), updated Dec 11.

This differs from earlier answer-layer angles (PIPE-005, PIPE-014, PIPE-024, PIPE-041, PIPE-051), which were about evidence contracts, code checks, splitting the question into parts, or a freshness gate. The know vs. act eval is EVAL-069.

## Sources

- [In Sight, But Out of Mind](https://arxiv.org/abs/2607.29433)
