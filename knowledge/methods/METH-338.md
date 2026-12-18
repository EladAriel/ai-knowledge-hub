# METH-338: Search-Engine Bench: can coding agents build your search?

## Summary

Many teams let coding agents build their RAG and search pipelines, but nobody had measured how good the result is. Search-Engine Bench has 47 real tasks covering search pipelines, model training and RAG. The agents build using public data and are scored on hidden questions. The agents usually produce code that runs. They struggle to meet a task's specific needs, to balance quality against speed and cost, to use test feedback, and to handle new questions. Why it matters: if Cursor agents build your retrieval, keep a hidden test set that the agent never sees. Next step: pick one task in the repo that's close to your stack and compare your setup against it. Who adopts: devs.

## Details

Reported Dec 11. Code: VectorSpaceLab/Search-Engine-Bench, Apache-2.0, 25 stars, updated that day.

## Sources

- [Search-Engine Bench paper (arXiv)](https://arxiv.org/abs/2612.16984)
- [Search-Engine Bench code (Apache-2.0)](https://github.com/VectorSpaceLab/Search-Engine-Bench)
