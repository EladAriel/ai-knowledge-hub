# METH-314: OntologyBench: AI-built semantic layers don't help yet, but human-checked ones do

## Summary

Data agents working over company databases and Power BI need a map of which tables, columns, joins and business terms mean what. Teams increasingly let an LLM build that map automatically. The benchmark covers 109 real data sets and 311 checked questions. A human-verified map adds 8.2–13.2 points for every agent. Auto-built maps score at most 0.59, give no significant gain, and hurt when the joins are wrong. General coding agents beat dedicated map-building tools. Fixing the map based on failures helped only on questions it had already seen. Why it matters: if your plan is "the LLM builds our knowledge graph or semantic layer," set aside time for people to review the joins and metric definitions. That's where the value is. Next: run their task 2 with your own agent, once with no map and once with the gold map, to see the gap on your stack. Who adopts: architects.

## Details

Reported Dec 8 (end-to-end). Code: [HKUST-KnowComp/OntologyBench](https://github.com/HKUST-KnowComp/OntologyBench), Apache-2.0. Data: [OntologyBench on Hugging Face](https://huggingface.co/datasets/Eason-nuo/OntologyBench), non-commercial. Related earlier rows on semantic layers: METH-147 (Databricks Genie Ontology) and METH-174 (Living Context Graphs). The finding is that an auto-built map did not help, and a human-verified map did.

## Sources

- [OntologyBench](https://arxiv.org/abs/2612.10226)
- [OntologyBench code (Apache-2.0)](https://github.com/HKUST-KnowComp/OntologyBench)
- [OntologyBench data (non-commercial)](https://huggingface.co/datasets/Eason-nuo/OntologyBench)
