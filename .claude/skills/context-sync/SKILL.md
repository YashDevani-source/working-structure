---
name: context-sync
description: Update the project context files in .claude/context/ (project, decisions, worklog, todo) and CLAUDE.md to reflect work done in this session. Use at the end of a task, or when the user says "sync context", "update context", "log this" or "save progress".
---

# Context sync

Bring `.claude/context/` up to date with what happened in this session.

1. Check what changed: `git status`, `git diff --stat`, and recent `git log --oneline -10`. Combine that with what you did in this conversation.
2. Update each file only if something relevant changed:
   - **`worklog.md`**: add a new entry at the top with today's date (`YYYY-MM-DD`), 2–5 bullets on what was done, and follow-ups.
   - **`todo.md`**: tick finished items (move to Done with date), add new follow-ups, add any bugs found to Known issues.
   - **`decisions.md`**: append an entry for each non-obvious choice made (library, structure, trade-off), with the why.
   - **`project.md`**: update layout, stack, services, ports and env var names if they changed. Bump `_Last updated_`.
   - **`CLAUDE.md`**: update Commands and Conventions if new scripts, packages or rules were added.
3. Keep it short and factual. Don't paste diffs or code; git has those. Never write secret values.
4. Finish with a 2–3 line summary to the user of what you updated.
