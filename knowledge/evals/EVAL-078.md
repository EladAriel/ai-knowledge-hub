# EVAL-078: Eval: the sabotage test

## Summary

Under a day (Dec 23). Take 20 questions, including 5 your documents can't answer. Run them twice: once with your normal prompt, and once without the "answer only from the sources" rule. Your eval should flag the made-up answers in the second run. If it misses them, fix the eval first.

## Details

The Dec 23 eval to try (stage: agent/answer). In a mutation-testing study (arXiv 2612.37218), removing that rule led to made-up content in 9 of 32 answers. It used one unusual archive of 15th-century books, so your numbers will differ. Unlike EVAL-070 (the "I don't know" test), which scores answers to unanswerable questions, this checks whether your own eval notices when a prompt change makes the agent make things up. It goes with PIPE-068.

## Sources

- [Mutation-testing study (arXiv, Dec 22)](https://arxiv.org/abs/2612.37218)
