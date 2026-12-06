# Project state

_Last updated: 2026-12-06_

## Overview

Repo for backend server code. Currently an empty scaffold: no source files, no dependencies.

## Layout

```
servers/
├── package.json        # root, pnpm 12.26.0, ESM
├── pnpm-lock.yaml
└── server/
    └── package.json    # first server package, ESM, no code yet
```

## Stack

- Runtime: Node.js (version not pinned yet)
- Package manager: pnpm 12.26.0
- Module system: ESM
- Framework: _not chosen_
- Database: _not chosen_
- Language: JavaScript (TypeScript _not decided_)

## Services

| Service | Path | Port | Purpose |
|---------|------|------|---------|
| server  | `server/` | — | _TBD_ |

## Environment variables

_None yet._ List each one here with a short description (never the value).

## Open questions

- What is `server/` for, and will there be more servers?
- Should this become a pnpm workspace (`pnpm-workspace.yaml`)?
- Framework, database and deployment target.
