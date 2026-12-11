# METH-322: PDFs to a database: use code first, and LLMs only for messy text

## Summary

Company knowledge sits in PDF reports, and errors from LLM extraction are hard to spot. The fix: fixed tables and charts are read by code. Only free text and odd layouts go to small local models (Qwen3-8B, Qwen2.5-VL-7B) on an 8 GB laptop GPU. A rule layer then gives each value a trust label. An engineer labelled 6 reports blind: 92.9% of 591 fields were correct, and the tables read by code were right on every field. All 53 values that failed a check came from the LLM. On a chart, parsing the drawing got 98.5% of values right, against 47.2% for the best vision-model route. Caveats: it covers one domain (drilling reports from three wells), it's a preprint, and the repo has 0 stars. An agent on top scored only 0.43 on 52 questions, mostly because the database didn't hold the answer. Why it matters: don't send everything through an LLM. Know how each value was extracted, and keep that next to the value. Next: store an extraction method (code, LLM, or vision) on every field, and spot-check the LLM-made ones first. Who adopts: devs, architects.

## Details

Reported Dec 8 evening (ingestion). Code: [hamedsahebi/forge-drilling-llm](https://github.com/hamedsahebi/forge-drilling-llm), MIT. Lightfoot was left out of that source note as a repeat from Nov 10.

## Sources

- [PDFs to a database: code first, LLMs only for messy text](https://arxiv.org/abs/2612.09022)
- [forge-drilling-llm (MIT)](https://github.com/hamedsahebi/forge-drilling-llm)
