# Development Rules — PTTS SmartSensor Dashboard

These rules apply to every development session. No exceptions.

---

## Rule 1 — Sync Before Work

**Always pull and confirm clean state before starting any session.**

```bash
git pull origin main
git status
```

If there are uncommitted changes or merge conflicts, resolve them first. Do not begin new work on a dirty working tree.

---

## Rule 2 — Changelog Before Push

**Log every change in `CHANGELOG.md` under `[Unreleased]` before pushing.**

- Added → new features or files
- Changed → modifications to existing behavior
- Fixed → bug corrections
- Removed → deletions

Version bumps follow Semantic Versioning:
- `PATCH` (0.1.x) — bug fixes
- `MINOR` (0.x.0) — new features, backward-compatible
- `MAJOR` (x.0.0) — breaking changes

---

## Rule 3 — Data Source

The PTTS SmartSensor website is the **source of truth** for sensor types, data schema, and API structure.

Reference: [PTTS SmartSensor](https://ptts.id/smartsensor)

Do not fabricate sensor field names or data structures. If the source is unreachable, pause and confirm with Adam before proceeding.

---

## Rule 4 — Commit Convention

```
type(scope): short description

Types: feat | fix | chore | docs | refactor | test | style
```

Examples:
```
feat(dashboard): add real-time voltage chart
fix(api): handle null sensor readings
docs(readme): update stack table
```

---

## Rule 5 — Folder Hygiene

- No files at root level except configs and the four docs (README, CHANGELOG, DEV_RULES, CLAUDE)
- All source code lives in `src/`
- All markdown documentation lives in `docs/`
- No `node_modules/`, `.next/`, `dist/` committed to git

---

## Rule 6 — Environment Variables

- Never commit `.env` files
- Always maintain `.env.example` with all required keys (no values)
- Document every new env variable in `.env.example` immediately upon adding it

---

## Rule 7 — Branch Strategy

- `main` — stable, always deployable
- `dev` — active development
- Feature branches: `feat/short-description`
- Hotfix branches: `fix/short-description`

Merge into `main` only via pull request.
