# BUG-049 — README Base URLs Duplicate API Prefix

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Docs/Config | Both | Unresolved |

## 1. Bug ID & Title
BUG-049 — README Base URLs Duplicate API Prefix

## 2. Location & Steps to Reproduce
**Page / feature:** API base URL setup in both READMEs
**Code:** `backend/README.md:101` — documents `http://localhost:5000/api/api`; `frontend/README.md:59` — its commented production example repeats that local URL; `frontend/src/services/api.js:5` and `frontend/src/services/courses.api.js:4` — combine the base URL with `/courses`; `backend/app.js:55-67` — mounts routes at `/api/...`.

Steps:
1. Use the frontend README's commented `VITE_API_BASE_URL` example as the configured base URL.
2. Open `/courses` and inspect the course list request.
3. Observe a request to `GET /api/api/courses`, while the backend route is mounted at `/api/courses`.

## 3. Expected vs. Actual Result
**Expected:** The base URL ends with one `/api`, matching the backend route prefix.
**Actual:** The documented URL duplicates `/api`, so the frontend's `/courses` request targets `/api/api/courses` and does not match a backend route.

## 4. Severity & Evidence
**Severity:** Low — this is a documentation/configuration typo with a straightforward workaround.  **Priority:** P4
**Evidence:** TODO
**Root cause:** Both README examples append an extra `/api` to the backend base URL.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: desktop 1280
- Logged in as: guest
- Capture: the Network request to `/api/api/courses` and its 404 response after using the documented example
- Also capture: the two README lines and backend route mounts at `backend/app.js:55-67`
- Save as: `bugs/evidence/BUG-049-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The Axios client appends `/courses` to the configured base URL, and the backend mounts the corresponding route under a single `/api` prefix.
**Status:** Unresolved
