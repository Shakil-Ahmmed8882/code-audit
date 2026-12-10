# BUG-003 — Invalid JWT Gets 404 From /me

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Auth | Backend | Unresolved |

## 1. Bug ID & Title
BUG-003 — Invalid JWT Gets 404 From /me

## 2. Location & Steps to Reproduce
**Page / feature:** Auth API `GET /api/auth/me`
**Code:** `backend/src/routes/auth.routes.js:11` — protected route; `backend/src/middlewares/authMiddleware.js:13-19` — token verification; `backend/src/controllers/auth.controller.js:23-29` — current-user handler

Steps:
1. Send `GET /api/auth/me` with `Authorization: Bearer not-a-valid-jwt`.
2. Observe the response.

## 3. Expected vs. Actual Result
**Expected:** The invalid token is rejected with HTTP 401 before the current-user handler runs.
**Actual:** The verification catch calls `next()` without setting `req.user`. The handler then dereferences `req.user.id`, catches that error, and responds with HTTP 404.

## 4. Severity & Evidence
**Severity:** Medium — invalid credentials produce a server-side handler error and the wrong HTTP status.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The JWT verification failure path advances the request instead of returning an unauthorized response.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/auth/me` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: guest
- Capture: request with the malformed Bearer token and the resulting HTTP 404 response
- Also capture: code at `backend/src/middlewares/authMiddleware.js:17-19`
- Save as: `bugs/evidence/BUG-003-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. `jwt.verify` throws for the malformed token; the catch advances to `/me`, whose missing `req.user` access is caught and mapped to 404.
**Status:** Unresolved