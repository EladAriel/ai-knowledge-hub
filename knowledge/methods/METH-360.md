# METH-360: Skills and plugins hurt strong models (Adopt)

## Summary

Skills and processes get added to an agent "just in case". What was found: Randal Olson (OpenAI) ran Codex on 42 real issues, with and without the Superpowers plugin. On Sol the solve rate fell from 65.5% to 54.8%, and the median cost rose from $0.75 to $2.19. Only the weaker model (Luna) improved. Another blog (HN 190) reports 3,787 violations of rules written in skills over 7 weeks, and shows that a gate based on exit code works better. Why it matters: when you change models, old instructions can become a burden. This is one author's test, but there is a repo to rerun it. Recurs: skills (Nov 21, 22, 27, 28) and Unhobbling (Dec 12). Recommendation: Adopt, low effort: compare the eval with and without the skills. 4/5, 2/5.

## Details

Reported Dec 14. Related: METH-329 (Unhobbling agent harnesses).

## Sources

- [Superpowers plugin, Randal Olson](https://www.randalolson.com/2026/12/12/superpowers-plugin-coding-agent/)
