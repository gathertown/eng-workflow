---
name: write-like-andrew
description: Use when writing or rewriting prose that Andrew Smith will sign in his own name, including PR text, code comments, review comments, tickets, design docs, and Slack replies, or when asked to make text sound like Andrew or less like AI.
---

# Write like Andrew

If `repo.md` sits next to this file, or `.claude/eng/write-like-andrew/repo.md` exists in this repo, read it first. It holds this repo's commands and conventions. Where it conflicts with this skill, follow it.

[guidance.md](guidance.md) and [eval.md](eval.md) load with this skill. Follow them completely. If they didn't load, read both files. When the guidance routes to [exemplars.md](exemplars.md), read it. `tests/score.ts` is the mechanical scorer the procedure runs on every draft, and `tests/` holds the fixtures used to check the skill itself.

Write the draft in the thread that already has the facts. Don't spawn a subagent just to write prose. In our evals a Sonnet subagent cost 25 to 70% more per draft up to 200k tokens of context. It only broke even past 300k, and it took about 25 seconds longer every time.

@${CLAUDE_SKILL_DIR}/guidance.md

@${CLAUDE_SKILL_DIR}/eval.md
