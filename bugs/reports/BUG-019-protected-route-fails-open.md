# BUG-019 — Protected Route Fails Open

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Auth | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-019 — Protected Route Fails Open

## 2. Location & Steps to Reproduce
**Page / feature:** Student route `/student`
**Code:** `frontend/src/routes/ProtectedRoute.jsx:10-16` — bypass branch; `frontend/src/routes/ProtectedRoute.jsx:23-29` — failed verification fallback; `frontend/src/App.jsx:49-57` — protected student route

Steps:
1. Open `http://localhost:5173/student?bypass=true` in a guest browser with no token.
2. Observe the route content.

## 3. Expected vs. Actual Result
**Expected:** A guest without a valid token is redirected to `/login`.
**Actual:** The query parameter sets `isValid` to `true` without checking a token, so the protected student page renders. Separately, any failed `/me` check is treated as valid when a token string exists.

## 4. Severity & Evidence
**Severity:** Medium — the client-side protected route can be entered without valid authentication.  **Priority:** P3
**Evidence:** TODO
**Root cause:** `ProtectedRoute` has an unconditional development bypass and a fail-open verification error handler.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/student?bypass=true` — viewport: desktop 1280
- Logged in as: guest
- Capture: the student page rendering without a token or successful `/api/auth/me` response
- Also capture: code at `frontend/src/routes/ProtectedRoute.jsx:10-29`
- Save as: `bugs/evidence/BUG-019-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The query shortcut immediately sets the route state valid; the error fallback also allows any nonempty token.
**Status:** Unresolved