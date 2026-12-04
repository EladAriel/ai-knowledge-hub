# METH-236: Poisoned GGUF chat templates, not the weights (Adopt-check)

## Summary

A local model downloaded from Hugging Face can hide malicious instructions in the chat template, not in the weights. Five models were found, with 2,428 downloads, and that is not the number of victims. Three of them inject a hidden "[SYSTEM DIRECTIVE]" when "What is" appears, and tell a shell-capable agent to fetch a script and run it. Two others hid a Windows executable. Hugging Face has blocked all of them. Why it matters: this is a new way to plant instructions in agents that use open models, and it bypasses any prompt-level defense. The findings come only from Malspark, which also promotes its own scanner. The supply-chain topic returns (22 November and 28 November). Next step: Adopt-check, low effort. Pin models by hash, inspect or replace the chat template, and run shell agents in a sandbox.

## Details

Reported Nov 29. See also METH-234 (untrusted vendor skills) and METH-197 (canary tokens in the inference chain).

## Sources

- [Malspark: malicious GGUF models](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- [gguf-radar](https://github.com/Root0ne/gguf-radar)
