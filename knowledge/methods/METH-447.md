# METH-447: Muse Glimmer 1.5: worth running on your own GPU, poor value through OpenRouter

## Summary

Meta released Muse Glimmer 1.5 on Dec 18. It is a 30B open-weight coding and agent model under Apache 2.0, with a 1M context window. Price on OpenRouter: $0.30 in / $1.20 out per 1M tokens (`meta/muse-glimmer-1.5`). Locally the weights are free; the Hugging Face card says the 4-bit checkpoints are built for 24/32 GB consumer hardware. No official Codex or Claude Code support was found. Use it for private code that can't leave your machine, offline well-scoped coding tasks where you can wait, and as a local pick: Artificial Analysis ranks it the highest-scoring open-weights model under 40B on its Intelligence Index. Skip it for cheap cloud coding (Muse Ember 1.1, $0.07 / $0.35, coding agent index 46 vs 36), summaries and triage (Mistral 5 Flash, $0.084 / $0.24, 43 vs 36), and orchestration, hard bugs and final review (Sonnet 5.6, $2 / $10, 57 vs 36). CI/CD: only on a self-hosted GPU runner for overnight jobs such as draft tests or a first-pass review; not as a merge gate.

## Details

Reported Dec 23. Gotchas: slow at max effort, about 249 minutes and $2.77 per Intelligence Index task, against 6.4 minutes and about $0.09 for Ember 1.1. Locally, about 12 tokens/s on a DGX Spark; with Meta's DFlash-2 draft model on, about 28 tokens/s on a 4,096-token prompt and 43 on a 512-token prompt, so turn the draft model on. Its general knowledge is weak, so give it the docs and repo context. For a coding-agent harness: no OpenRouter swap needed. Ember 1.1, listed as free on Dec 12, is now $0.07 / $0.35 on OpenRouter, so drop any $0 cost assumption. Related: METH-409 (Muse Glimmer 1.5 as a new term) and METH-125 (Muse Ember as a new term).

## Sources

- [Muse Glimmer 1.5 model card (Apache 2.0)](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
- [Muse Glimmer 1.5 on OpenRouter](https://openrouter.ai/meta/muse-glimmer-1.5)
- [Artificial Analysis: Muse Glimmer 1.5](https://artificialanalysis.ai/articles/meta-muse-glimmer-1-5)
- [Local speed test (DGX Spark)](https://sebastianraschka.com/blog/2026/muse-glimmer-1-5-vs-qwen4.html)
