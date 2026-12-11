# METH-310: New terms (Dec 7, methods): Gemini system_input, Harness Sensitivity Audit, Stopped-state score

## Summary

One-line mentions from the Dec 7 methods digest that did not become a full item (no full evaluations).

## Details

system_input in the Gemini API: you can update system instructions and tools mid-conversation without losing the cache ([blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)). Continues the cache topic from 2 December. See also METH-266.

Harness Sensitivity Audit: test each harness setting on its own. 30 tools similar to the real ones dropped success by up to 9 points ([arXiv 2612.06911](https://arxiv.org/abs/2612.06911)). The harness topic returns for a seventh day in a row.

Stopped-state score: also score the code the agent left when it ran out of steps, and that flips the winner on SWE-bench ([arXiv 2612.06816](https://arxiv.org/abs/2612.06816)).

CPIO, the name used in the source note for a model that quietly bypasses an instruction because it "knows better," is covered on METH-307, not repeated here.

Filtered and therefore not added: the wave of headlines on the Anthropic/OpenAI cryptography statement; Hatchery (already reported on 6 December, merged into METH-299 from the source note); a gist of "LLM UI smells" (design signs, not a method); an opinion post "local models are good enough"; and a tweet about Claude burning tokens on bug reports (an anecdote).

## Sources

- [Gemini API mid-conversation updates (system_input)](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [Stopped-state score](https://arxiv.org/abs/2612.06816)
