# Decisions

Append-only. Newest at the bottom. Don't edit old entries; add a new one that supersedes them.

Format:

```
## YYYY-MM-DD — Short title
**Decision:** what was chosen
**Why:** the reason / alternatives rejected
**Impact:** what this affects
```

---

## 2026-12-06 — pnpm as package manager
**Decision:** Use pnpm 12.26.0, pinned via `packageManager` and `devEngines`.
**Why:** Set in the initial commit.
**Impact:** Always use `pnpm`; never commit `package-lock.json` or `yarn.lock`.

## 2026-12-06 — ESM only
**Decision:** All packages use `"type": "module"`.
**Why:** Set in the initial commit.
**Impact:** Use `import`/`export`; no `require`.
