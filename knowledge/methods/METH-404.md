# METH-404: INTELLECT-4: an open RLM model trained together with its harness (Pilot)

## Summary

Problem: long-running agents break when the context fills up, and open models are usually not trained to work with harness mechanisms. Solution: an open-weight model from Prime Intellect (284B MoE / 13B active, 1M context, on DeepSeek-V4-Flash), trained as a Recursive Language Model with Prime Agent: it runs Python in a persistent kernel, calls tools from code, splits work into sub-agents and compresses context on its own. The whole stack is open. Why it matters: 54.3% average (62.0% on knowledge work) at a lower cost than Inkling 2 Small (594B). Authors' claim only, and it was evaluated in a dedicated harness. Next: Pilot (for long tasks on open weights), medium effort.

## Details

Reported Dec 19.

## Sources

- [INTELLECT-4](https://www.primeintellect.ai/blog/intellect-4)
- [INTELLECT-4 on Hugging Face](https://huggingface.co/PrimeIntellect/INTELLECT-4)
