# METH-477: A memory is not a permission: keep approvals in a separate record

## Summary

Problem: an agent remembers an instruction and treats it as approval to act. Summarizing or merging memories can widen that approval. Solution: keep approvals in a separate record: who approved, which value, for what purpose, until when. Check it before each sensitive tool call. Numbers: unauthorized calls succeeded 0.84% of the time on average, while 95.56% of normal tasks still worked. Limit: it's a prototype, and no code is linked. On the τ-bench test, normal task success fell from 65% to 55%. Next: list the tool fields that memory can fill today, such as recipient, amount or path. Require fresh approval for the risky ones.

## Details

From a Dec 27 review (architects, devs): "Memory Is Not Permission" (arXiv, Dec 24). The same paper appeared as the new term ATLAS-Scope in a Dec 26 review (METH-467).

## Source notes

### Problem and solution

- Audience: architects and developers.
- **Problem:** An agent may remember an instruction and interpret that memory as authorization to act. Summarizing memories or merging them can expand the scope of that authorization.
- **Solution:** Store approvals separately, recording who gave the approval, which value was approved, for what purpose, and until when. Consult this record before every sensitive tool call.

### Results and limitations

- On average, unauthorized calls succeeded in 0.84% of cases.
- Meanwhile, 95.56% of normal tasks continued to succeed.
- The implementation is a prototype, and no code is linked.
- In the τ-bench test, success on normal tasks decreased from 65% to 55%.

### Next step

1. Identify the tool fields that memory can currently populate, for example the recipient, an amount, or a file path.
2. Require a new approval for the fields that carry risk.

## Sources

- [Memory Is Not Permission (arXiv, Dec 24)](https://arxiv.org/abs/2612.40629)
