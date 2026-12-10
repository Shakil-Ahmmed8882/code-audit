# BUG-017 — Database Errors Leak in Production

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Backend/DB | Backend | Unresolved |

## 1. Bug ID & Title
BUG-017 — Database Errors Leak in Production

## 2. Location & Steps to Reproduce
**Page / feature:** Any API request while the database connection fails
**Code:** `backend/app.js:38-46` — database middleware response; `backend/src/middlewares/errorMiddleware.js:7-16` — production error redaction

Steps:
1. Run the backend with an unreachable database configured.
2. Request any API route, for example `GET /api/courses`.
3. Inspect the HTTP 500 response body.

## 3. Expected vs. Actual Result
**Expected:** In production, return a generic database failure without raw driver details, consistent with the global error handler's production behavior.
**Actual:** The database middleware returns `err.message` in the `error` field for every environment, exposing the raw connection error to the client.

## 4. Severity & Evidence
**Severity:** Medium — production responses disclose internal database connection details during outages.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The database middleware constructs its own 500 response and bypasses the production redaction in `errorMiddleware`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/courses` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: guest
- Capture: HTTP 500 response body showing the raw `error` field (do not include credentials)
- Also capture: code at `backend/app.js:38-46`
- Save as: `bugs/evidence/BUG-017-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. On database middleware failure, the response embeds `err.message`; the global middleware suppresses 500 details in production but is not used on this catch path.
**Status:** Unresolved