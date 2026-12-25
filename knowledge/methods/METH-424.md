# METH-424: QVAC Grid (Tether): an open C++ inference engine without Python (Watch)

## Summary

Problem: under high parallel load (dozens of agents or users at once), the Python loop of vLLM and SGLang becomes a scheduling bottleneck, and GPUs sit idle. Solution: a version of SGLang (Apache 2.0) where the API, scheduler and model runner were rewritten in pure C++. It has speculative decoding and an OpenAI-compatible API, for servers with 1–8 GPUs. Why it matters: vendor claim only (64 users, 16K prompt, DeepSeek V4.1 Flash on 8×H100): 7,568 tok/s, 24% above vLLM and 39% above SGLang, with less GPU memory. It is new, currently aimed at H100/B300, and needs independent verification. Next: Watch (or Pilot for self-hosted inference on H100/B300), medium effort.

## Details

Reported Dec 21.

## Sources

- [QVAC Grid (Tether)](https://qvac.tether.io/blog/introducing-qvac-grid)
