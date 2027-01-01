# METH-458: GraphRAG gains without a graph database

## Summary

Problem: teams want answers built on extracted facts ("A owns B"), but don't want to run another database. Solution: use an LLM to extract the facts, then store them in a second index in the search engine you already have. Search both indexes and combine the results. Numbers: on 26K real Korean support docs, the right doc was found 71.4% of the time, vs 62.3% with text only. Answers improved by 4.6 points on average with GPT-5.1. Caveat: mixing the same facts into the document text made search worse (60.4%). Limits: offline test, no code linked; on HotpotQA answers didn't improve; with an open model the answer gain wasn't statistically solid. Next: extract facts from 200 docs into a separate collection and compare on 30 questions.

## Details

From a Dec 25 review (architects, devs). Assessment: this could fit MongoDB search, with no new system to run.

Dec 25 update: another Dec 25 review covered the same paper: finding the right information rose by 9.1 points and answer accuracy by 4.6 points on average, with almost no slowdown; pasting the same facts into the documents hurt instead. It calls it an improvement of an existing idea, tested only offline, and the gain didn't appear on every dataset. Next there: Pilot, low-medium effort: test on your own questions before buying a graph database.

## Source notes

### Storing extracted facts in a second index

- Audience: architects and developers.
- **Problem:** Teams would like answers to be based on extracted facts such as "A owns B", without having to operate an additional database.
- **Solution:** Have an LLM extract the facts and place them in a second index within the existing search engine. Query both indexes and merge the results.

### Results

- On 26K real Korean support documents, the correct document was retrieved 71.4% of the time, compared with 62.3% using text alone.
- With GPT-5.1, answers improved by an average of 4.6 points.
- Inserting those same facts directly into the document text hurt search performance, which fell to 60.4%.

### Limitations and application

- The evaluation was offline, and no code is linked.
- Answers did not improve on HotpotQA.
- With an open model, the improvement in answers was not statistically robust.
- The approach could be implemented with MongoDB search without operating a new system.
- **Next step:** Extract facts from 200 documents into a separate collection and run a comparison on 30 questions.

### Second review

- **Problem:** Teams want the benefits of GraphRAG without maintaining another database.
- **Solution:** A model extracts short facts from the documents (who → relation → what), and these facts are saved in a second index in the same search engine.
- **Findings:** On 26 thousand support documents, retrieval of the correct information increased by 9.1 points and answer accuracy increased by 4.6 points on average, with almost no slowdown. Inserting the same facts into the documents had the opposite effect and degraded performance.
- **Caveats:** This is an improvement on an existing idea. It was tested only offline, and the improvement did not occur on every dataset.
- **Next step:** Pilot, low to medium effort. Test it on your own questions before purchasing a graph database.

## Sources

- [GraphRAG Without a Graph Database (arXiv, Dec 24)](https://arxiv.org/abs/2612.40121)
