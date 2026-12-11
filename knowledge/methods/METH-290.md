# METH-290: Ask for the risky spots, not a confidence score

## Summary

I'm 85% confident and long explanations feel reassuring, but they don't tell you where to look. The fix: have the agent name the 1–3 places most likely to need your fix (file and lines, plus a one-line reason), then stop. In a 30-programmer study, highlighting the code most likely to need edits made people finish faster with more targeted edits; highlighting by the model's own probability helped no more than no highlighting at all (arXiv 2302.07248). Explanations made people accept AI advice whether it was right or wrong (CHI 2021, arXiv 2006.14779). A confidence score helped people judge when to trust the AI, but it didn't make their decisions more accurate (FAccT 2020, arXiv 2001.02114). A JetBrains design study found that reviewers want risk marked per file and per line; 63% of 43 surveyed developers expected it to cut their review effort (arXiv 2606.01969). Caveat: in the code-highlighting study, the risky spots came from real human edit data. An agent picking its own risky spots stands in for that, and nobody has tested whether it works as well.

## Details

Complements METH-256 and METH-289. Next: add Check first: up to 3 file:line spots, one-line reason each. No confidence % to the same report block.

## Sources

- [Highlighting likely-edit spots (30 programmers)](https://arxiv.org/abs/2302.07248)
- [Explanations raise acceptance whether right or wrong](https://arxiv.org/abs/2006.14779)
- [Confidence scores do not improve decision accuracy](https://arxiv.org/abs/2001.02114)
- [JetBrains: risk marked per file and line](https://arxiv.org/abs/2606.01969)
