# METH-432: Knowledge Compiler: turn files and sessions into a Markdown wiki for coding agents

## Summary

Problem: coding agents forget what they learned between sessions, and raw slides and PDFs are hard to search. Solution: it turns them into linked local Markdown notes that agents can query, plus a 3D graph view. It works with Claude Code, Codex, Gemini CLI and Cursor. Numbers (their own test): Gemini 3.8 Flash recalled 82.8% of the required facts from the compiled notes, vs 54.3% when searching the raw files. Caveats: the test is small (36 questions on a built-in sample vault of 21 notes made from 2 raw files), and the repo sits in Google Cloud's GitHub but says it is "not an officially supported Google product". Apache-2.0, 433 stars, v1.4.6 released Dec 22. Next: run it on 5 of your docs and ask 10 questions you already know the answers to. Who adopts: devs.

## Details

Reported Dec 23 (stage: agent/answer). Related: METH-274 (compiled wiki vs. chunk index) and PIPE-026 (search plus a compiled wiki).

## Sources

- [Knowledge Compiler repo (Apache-2.0)](https://github.com/GoogleCloudPlatform/knowledge-compiler)
