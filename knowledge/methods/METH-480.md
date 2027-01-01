# METH-480: BloodDB v0.7.0: version history for agent memory

## Summary

Problem: agents write to memory with no undo. When search gets worse, you can't tell which edit caused it. Solution: a single local file that saves every edit. An agent can work on its own branch, and you get diffs, 3-way merges, and search over any past version. It also has an MCP server for Claude Code, Codex and Cursor. The Studio demo finds the edit that pushed `deployment-guide` out of the top 3 results. Limits: experimental. It is written in Blood, a pre-alpha language, and Windows is unverified. Stored data is not encrypted, and a delete keeps old versions until you compact the file. The repo was created Dec 23, and v0.7.0 came out Dec 27. Next: open the Studio demo in the browser. Don't put it in production.

## Details

From a Dec 28 review (devs).

## Source notes

### Problem and solution

- Audience: developers.
- **Problem:** Writes that agents make to memory cannot be undone. If search quality declines, it is impossible to determine which edit was responsible.
- **Solution:** BloodDB uses one local file to record every edit.
- An agent can work on a separate branch. The database supports diffs, three-way merges, and searches against any previous version.
- An MCP server is provided for Claude Code, Codex, and Cursor.
- License and popularity: MIT, 143 stars.

### Demo

- The Studio demo illustrates how to locate the edit that caused `deployment-guide` to drop out of the top 3 search results.

### Limitations and next step

- The project is experimental.
- It is implemented in Blood, a pre-alpha programming language, and its behavior on Windows has not been verified.
- Data is stored without encryption.
- After a deletion, previous versions remain in the file until the file is compacted.
- The repository was created on Dec 23, and v0.7.0 was released on Dec 27.
- **Next step:** Open the Studio demo in a browser. Do not use BloodDB in production.

## Sources

- [BloodDB repo (MIT, 143 stars)](https://github.com/0xkernveil/BloodDB)
- [BloodDB Studio](https://0xkernveil.github.io/BloodDB/)
