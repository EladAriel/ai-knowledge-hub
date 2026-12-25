# METH-408: chonk.cpp: running large MoE models beyond VRAM on a single GPU (Watch / Pilot)

## Summary

Problem: running large open MoE models locally or cheaply (like Mistral 5 Nano 95B, about 50GB) hits the PCIe bottleneck when the weights are bigger than VRAM. Solution: patches to llama.cpp (CUDA/Vulkan) with a cache of hot experts in VRAM, overlap between PCIe loading and compute, and speculative decoding (MTP-2) with a compact rollback. Why it matters: 108.2 tok/s on a single RTX 3090 (2.45x plain llama.cpp at 4K), and 209 tok/s with 8 parallel requests, with negligible quality loss (+0.17% PPL). It opens a real option for cheap on-prem. Code and benchmark receipts are available. Currently mainly for NemoChonk/Qwen4-MoE. Next: Watch / Pilot, medium effort (if self-hosted inference on a cheap GPU is on the table).

## Details

Reported Dec 20. Repo: V3sr/chonk.cpp.

## Sources

- [chonk.cpp repo](https://github.com/V3sr/chonk.cpp)
