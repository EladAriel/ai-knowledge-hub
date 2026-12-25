# METH-426: Never mix questions with the plan: split Intent from Implementation

## Summary

Problem: when an agent outputs a plan and questions together, your answers clash with the draft and you re-read stale plans. Fix: block on Q&A before any draft, in two short passes: Intent (goal, scope, tradeoffs), then Implementation (APIs, edge cases, tests). Why: Anthropic found bundling questions into ExitPlanTool confused Claude when answers conflicted with the draft, and markdown question formats broke often; a dedicated blocking tool (AskUserQuestion) fixed it (company report). OpenAI Codex's plan template enforces the same split: explore, intent chat, implementation chat until "decision complete" (company repo). Tomorrow: add to your plan prompt: "Ask blocking intent questions first—no plan yet. After I answer, ask implementation questions, then write the plan."

## Details

Reported Dec 21 (faster plan-mode Q&A). Related: METH-388 (finish all questions before any code).

## Sources

- [Anthropic: seeing like an agent](https://claude.dev/blog/seeing-like-an-agent/)
- [Codex plan template](https://github.com/openai/codex/blob/main/codex-rs/collaboration-mode-templates/templates/plan.md)
