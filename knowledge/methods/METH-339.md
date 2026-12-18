# METH-339: Shared agent memory can leak when memories are written

## Summary

Memory tools like Mem0 use an LLM to merge each new message with stored memories. If reads are limited to each user's own records, that merge step can still skip the check. Finding: another user in the same shared pool writes a wrong guess about someone. The merge step pulls up that person's real record and copies the true value into a record the writer owns. This happened in 252 of 270 tries with Claude Haiku and with a DeepSeek model, and in 0 of 270 with gpt-4o-mini. Caveat: the authors set Mem0 up as one shared pool and left out its built-in per-user ID. The paper links code, but that link returns a 404. Why it matters: locking down reads isn't enough if the merge step can still see everyone's records. Next: check that your memory layer's merge or update step only sees records the writer is allowed to read. Who adopts: devs and architects.

## Details

Reported Dec 12 (permissions/ACL). The two-user write test is EVAL-067.

## Sources

- [Write-path leak in shared agent memory (arXiv)](https://arxiv.org/abs/2612.12108)
