# METH-227: Dell: fine-tune your embedding model on company words

## Summary

Dell's internal search agent, which covers Confluence, Jira and GitHub, kept failing on internal product names and acronyms. Off-the-shelf embeddings don't know them. The fix: they generated questions from their own Confluence chunks, added "hard negatives" (similar but wrong chunks), and fine-tuned an open-source embedding model. Cloud embeddings were not an option, because the data can't leave Dell. On a golden set of 300 expert-checked questions, the right source was found about 12% more often, and answer match rose a bit more than 4%. The speaker calls it "a good improvement, not a great success." It's a talk only, with no code. Next step: before any fine-tuning, count how many of your failed questions contain internal terms. If that's a big share, this is worth doing. For: devs.

## Details

Reported Nov 28.

## Sources

- [Dell: fine-tune enterprise RAG embeddings](https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/)
