# METH-218: When the docs cover only part of the question

## Summary

Users ask 3 things at once, and search finds docs for only 1. The model quietly fills in the other 2 from its own knowledge. Without a rule, the unsupported-claim rate was 0.71 for Claude Haiku 4.5 and 0.90 for Llama 3.1 8B. One sentence, "answer only from the material," dropped it to 0.00 and 0.06. What's left is harder to see: answers that overstate the doc, such as turning "many sites forbid bots" into "no." Also, a common faithfulness metric punishes correct "not in the docs" answers. Limits: a small pilot of 30 cases and 2 models, and the choice of judge changed the model ranking. The repo is MIT-licensed, with 1 star, and was updated on Nov 26. Why it matters: your company brain will get these partial questions every day, and a confident half-made-up answer hurts trust more than "I don't know that part." Next step: add the "only from the material" line, and a rule to name the parts not covered. For: devs and product. arXiv 2611.33428.

## Details

Reported Nov 26. Complements the answer-layer practice in PIPE-041 and the coverage test in EVAL-049.

## Sources

- [When the docs cover only part of the question](https://arxiv.org/abs/2611.33428)
- [vaahiiid/partial-knowledge-eval](https://github.com/vaahiiid/partial-knowledge-eval)
