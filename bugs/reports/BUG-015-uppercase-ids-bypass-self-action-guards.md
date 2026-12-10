# BUG-015 — Uppercase IDs Bypass Self-Action Guards

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Auth | Backend | Unresolved |

## 1. Bug ID & Title
BUG-015 — Uppercase IDs Bypass Self-Action Guards

## 2. Location & Steps to Reproduce
**Page / feature:** Admin user APIs `DELETE /api/users/:id`, `PATCH /api/users/:id/role`, and `PATCH /api/users/:id/ban`
**Code:** `backend/src/controllers/user.controller.js:16`, `31`, `45` — exact string self-checks; `backend/src/services/user.service.js:7-10`, `14-22`, `27-32` — Mongoose ID lookups/updates

Steps:
1. Authenticate as an admin whose ObjectId contains hexadecimal letters `a`–`f`.
2. Uppercase those letters in the admin's own ID and send `DELETE /api/users/<uppercase-own-id>`.
3. Observe the response and account state.

## 3. Expected vs. Actual Result
**Expected:** Reject a self-action with HTTP 400.
**Actual:** The uppercase string does not equal the lowercase JWT ID, so the guard is skipped. Mongoose casts the same hex ObjectId and the service deletes the current admin. The role and ban self-guards use the same comparison.

## 4. Severity & Evidence
**Severity:** Medium — the self-protection can be bypassed, allowing accidental self-deletion, demotion, or banning.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The controller compares unnormalized ID strings, while MongoDB ObjectId hex strings are case-insensitive when cast.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/users/<uppercase-own-id>` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: admin
- Capture: delete request using uppercase hex in the current admin ID and the successful deletion response
- Also capture: code at `backend/src/controllers/user.controller.js:12-19`
- Save as: `bugs/evidence/BUG-015-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The guards compare raw strings; the service passes the route ID to Mongoose `findById`/`findByIdAndDelete`, which casts ObjectId hex strings without regard to letter case.
**Status:** Unresolved