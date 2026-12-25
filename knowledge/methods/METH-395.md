# METH-395: ontology-anything: graph extraction that keeps only facts found in the source

## Summary

Problem: turning PDFs, Office files, tables and chats into a knowledge graph invents relations and loses track of where each fact came from. Solution: it reads structured files like tables with no model call, and sends only the rest to an LLM. It keeps a model's fact only if its quote is found in the cited source. Otherwise the fact is set aside in `held`, with the reason. Numbers (the authors' own): on Re-DocRED (60 Wikipedia docs), entity F1 is 0.889 vs 0.711 for plain LLM prompting, and relation F1 is 0.620 vs 0.256. 0 of 2,757 facts were unsupported, vs 10.09% for the baseline. Limits: with a schema other than the tuned one, relation F1 drops to 0.27–0.31, and 0.6–1.8% of facts are unsupported. Next: run it on 5 messy internal docs with your own schema, and compare with plain LLM extraction. Who adopts: devs, architects.

## Details

Reported Dec 19 (stage: enrichment). Repo: gogoymh/ontology-anything (Rust, Apache-2.0, 1,261 stars, updated that day). The enrichment practice (PIPE-065) and the schema-shift check (EVAL-074) come from this item.

## Sources

- [ontology-anything repo (Apache-2.0)](https://github.com/gogoymh/ontology-anything)
