# BUG-005 — Assignment Course Filter Is Ignored

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Backend | Unresolved |

## 1. Bug ID & Title
BUG-005 — Assignment Course Filter Is Ignored

## 2. Location & Steps to Reproduce
**Page / feature:** Admin assignment list API `GET /api/admin/assignments`
**Code:** `backend/src/routes/admin.routes.js:15` — list route; `backend/src/controllers/admin.controller.js:43-46` — service call; `backend/src/services/admin.service.js:40-48` — filter query; `backend/src/models/AssignmentSubmission.js:6` — course field

Steps:
1. Ensure submissions exist for at least two courses and authenticate as an admin.
2. Send `GET /api/admin/assignments?courseId=<one-course-id>`.
3. Inspect the response for submissions belonging to the other course.

## 3. Expected vs. Actual Result
**Expected:** The response contains only submissions for the requested course.
**Actual:** The controller calls `getAssignments()` without forwarding `req.query`, so the service receives its empty default and returns submissions from all courses. The service filter also names `courseId`, while the model stores the reference as `course`.

## 4. Severity & Evidence
**Severity:** Medium — admins cannot narrow the assignment list by course and must search the full result.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The controller drops the query parameters; the service's optional filter targets `courseId` rather than the schema's `course` field.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/admin/assignments?courseId=<course-id>` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: admin
- Capture: filtered request and response containing a submission from a different course
- Also capture: code at `backend/src/controllers/admin.controller.js:43-46`
- Save as: `bugs/evidence/BUG-005-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The route calls the controller, which does not pass the query; the service defaults to an empty filter. The schema confirms the reference field is `course`.
**Status:** Unresolved