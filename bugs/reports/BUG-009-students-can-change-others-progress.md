# BUG-009 — Students Can Change Others' Progress

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Auth | Backend | Unresolved |

## 1. Bug ID & Title
BUG-009 — Students Can Change Others' Progress

## 2. Location & Steps to Reproduce
**Page / feature:** Enrollment API `PATCH /api/enrollments/:enrollId/complete-lesson`
**Code:** `backend/src/routes/enrollment.routes.js:17-21` — authenticated route; `backend/src/controllers/enrollment.controller.js:25-30` — forwards only the enrollment and lesson IDs; `backend/src/services/enrollment.service.js:36-62` — loads and updates by enrollment ID

Steps:
1. Authenticate as student B and obtain the ID of student A's enrollment.
2. Send `PATCH /api/enrollments/<student-A-enrollId>/complete-lesson` with a valid lesson ID.
3. Inspect student A's enrollment progress.

## 3. Expected vs. Actual Result
**Expected:** The endpoint updates only an enrollment owned by the authenticated student; another student's enrollment is rejected.
**Actual:** The service finds the record using only `enrollId`, updates its progress, and saves it without checking its `student` against the authenticated user.

## 4. Severity & Evidence
**Severity:** High — an authenticated student can alter another student's progress when they have that enrollment ID.  **Priority:** P2
**Evidence:** TODO
**Root cause:** The controller does not pass `req.user.id` to the service, and the service performs no ownership check.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/enrollments/<enroll-id>/complete-lesson` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: student B, acting on student A's enrollment
- Capture: request using the other student's enrollment ID and the updated progress response
- Also capture: code at `backend/src/services/enrollment.service.js:36-46`
- Save as: `bugs/evidence/BUG-009-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The route requires authentication but passes only the requested enrollment ID and lesson ID; the service looks up by ID alone and mutates that document.
**Status:** Unresolved