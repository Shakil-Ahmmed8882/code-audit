# BUG-044 — Admin List Endpoints Return Entire Collections

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Performance | Backend | Unresolved |

## 1. Bug ID & Title
BUG-044 — Admin List Endpoints Return Entire Collections

## 2. Location & Steps to Reproduce
**Page / feature:** Admin enrollment, assignment, and user tables
**Code:** `backend/src/services/admin.service.js:26-36,40-48` and `backend/src/services/user.service.js:3-5` — each query returns all matching documents without pagination or a limit; the frontend filters/maps the returned arrays locally.

Steps:
1. With a large number of enrollments, assignment submissions, or users, open the corresponding admin list page.
2. Observe that the endpoint returns and the page loads the entire collection rather than a page of rows.

## 3. Expected vs. Actual Result
**Expected:** Admin tables fetch bounded pages and request additional rows as needed.
**Actual:** The services read all matching records, populate referenced documents, and return the full arrays; response size and processing grow with the entire database.

## 4. Severity & Evidence
**Severity:** Medium — growing collections increase database work, response size, and browser rendering time for every admin list. **Priority:** P3
**Evidence:** TODO
**Root cause:** The list queries have no page/limit parameters and the client has no server-side pagination.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin/enrollments`, `/admin/assignments`, or `/admin/users` — viewport: desktop 1280
- Logged in as: admin
- Capture: a large list response returning all rows and the corresponding full table
- Also capture: code at the cited admin and user service lines
- Save as: `bugs/evidence/BUG-044-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The service queries have no pagination or result limit.
**Status:** Unresolved