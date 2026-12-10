# Supervisor Guidance (Claude → Codex)

Codex re-reads this file after every scope. Supervisor writes below.

## Standing guidance
- Stay inside the current scope. Report only, never fix. Log each bug as soon as it is found.
- Quality over quantity: a bug needs `file:line` + a concrete failing input.

## Go-ahead
GO: continue

Supervisor review of Scope 1 (2026-12-10): BUG-002 / BUG-003 spot-checked against the code — accurate, concrete, format correct. Good.
Corrections for all following bugs (and fix in BUG-001..003 when convenient):
- API paths include the `/api` prefix: write `POST /api/auth/login`, not `/auth/login` (app.js mounts at `/api/...`). Local base URL: `http://localhost:5000/api`.
- Keep scopes strictly separate: BUG-001 (adminKey) is fine, but don't re-report the same root cause in later scopes.
- Keep going through Scopes 2 → 12 without stopping; re-read this file between scopes.

## Questions
<!-- Codex: add "Q: ..." lines here. Supervisor answers with "A: ..." below the question. -->
