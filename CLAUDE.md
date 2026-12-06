# CLAUDE.md

Guidance for Claude Code (and any AI assistant) working in this repository.

## Project

`servers` — a pnpm-managed Node.js repo holding backend server code.

- Root package: `servers` (ESM, `"type": "module"`)
- `server/` — the first server package (ESM, currently empty scaffold)
- Package manager: **pnpm 12.26.0** (pinned via `packageManager` / `devEngines`). Never use npm or yarn.

> Purpose, stack and deployment target are still being decided — see `.claude/context/project.md` and keep it current.

## Commands

```bash
pnpm install            # install dependencies (root)
pnpm --dir server <cmd> # run a script inside server/
```

No build, lint, test or dev scripts exist yet. When you add one, list it here.

## Conventions

- ES modules only (`import`/`export`), no CommonJS.
- Keep each server self-contained in its own folder with its own `package.json`.
- Secrets live in `.env` files, which are gitignored. Never commit or print them.
- Match the style of surrounding code; don't add dependencies without a reason noted in `decisions.md`.

## Context system — read this before working

Long-lived project memory lives in `.claude/context/`. It exists so any new session (human or AI) can pick up where the last one stopped.

| File | What goes in it | When to update |
|------|-----------------|----------------|
| `.claude/context/project.md` | Current architecture, stack, services, env vars, how things connect | When structure or stack changes |
| `.claude/context/decisions.md` | Append-only log of decisions and why | When a non-obvious choice is made |
| `.claude/context/worklog.md` | Dated log of completed work sessions | At the end of every meaningful task |
| `.claude/context/todo.md` | Open tasks, known bugs, next steps | When tasks are added, finished or found |

Current project state (auto-loaded):

@.claude/context/project.md

### Rules for AI sessions

1. **At start:** read `todo.md` and the last few entries of `worklog.md` before making changes.
2. **During work:** if you make a design choice someone could later question, add it to `decisions.md`.
3. **At end:** run `/context-sync` (or follow its steps by hand) so the context files reflect what changed.
4. Keep entries short and factual. Use absolute dates (`YYYY-MM-DD`), not "yesterday".
5. Don't duplicate what git already records (diffs, file lists). Record the *why* and the *state*.
6. If this file goes out of date (new commands, new packages), fix it in the same change.
