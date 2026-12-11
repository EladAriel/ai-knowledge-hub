# METH-324: Deleted docs keep living in agent memory

## Summary

A doc gets deleted, or someone's access is removed, but cached answers and notes the AI wrote from it still answer questions. The fix: record which source each note came from when it's written. When a source is revoked, you have three cleanup options. Deleting everything derived from it removes every bad claim but also good notes. Filtering those notes by content keeps more good ones but lets some bad claims through. Rewriting the notes loses some content that was correct. Numbers: the model that writes the notes matters a lot. On one fixed subset, GPT-5.6 Sol kept 36 of 43 target facts, while Claude Haiku kept 10 of 43. Why it matters: filtering by permission at search time isn't enough. A company brain with memory needs a way to forget a source. Next: add a `source_ids` field to every note your agents write. This is a workshop paper with no code. Who adopts: architects.

## Details

Reported Dec 9. Related earlier rows: PIPE-044 and PIPE-048 (derived items keep their source IDs, so edits and deletes reach them) and EVAL-057 (revocation-lag test). The added finding is the trade-off among three cleanup options for notes, and that the note-writing model changes how many target facts survive.

## Sources

- [LLM Memory After Source Revocation](https://arxiv.org/abs/2612.12564)
