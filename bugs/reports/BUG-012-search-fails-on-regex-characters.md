# BUG-012 — Search Fails on Regex Characters

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Backend | Unresolved |

## 1. Bug ID & Title
BUG-012 — Search Fails on Regex Characters

## 2. Location & Steps to Reproduce
**Page / feature:** Public course list API `GET /api/courses?search=...`
**Code:** `backend/src/services/course.service.js:21-25` — inserts raw search text into MongoDB regex queries; `backend/src/controllers/course.controller.js:6-14` — converts query errors to HTTP 400

Steps:
1. Request `GET /api/courses?search=%5B` (search text is `[`), or search for a title containing that character.
2. Observe the response.

## 3. Expected vs. Actual Result
**Expected:** Treat `[` as a literal search character and return matching course titles.
**Actual:** The raw `[` is used as an incomplete regular expression, causing the query to fail and the endpoint to return HTTP 400.

## 4. Severity & Evidence
**Severity:** Medium — ordinary search text containing regex syntax cannot be searched.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The search string is interpolated into `$regex` without escaping regex metacharacters.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/courses?search=%5B` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: guest
- Capture: request with search text `[` and the resulting HTTP 400 response
- Also capture: code at `backend/src/services/course.service.js:21-25`
- Save as: `bugs/evidence/BUG-012-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The service places the query value directly in a `$regex` expression; `[` is an incomplete regex character class, and the controller returns query errors as HTTP 400.
**Status:** Unresolved