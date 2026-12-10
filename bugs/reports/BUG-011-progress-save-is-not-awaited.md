# BUG-011 — Progress Save Is Not Awaited

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Backend/DB | Backend | Unresolved |

## 1. Bug ID & Title
BUG-011 — Progress Save Is Not Awaited

## 2. Location & Steps to Reproduce
**Page / feature:** Enrollment API `PATCH /api/enrollments/:enrollId/complete-lesson`
**Code:** `backend/src/services/enrollment.service.js:60-62` — starts save and returns; `backend/src/controllers/enrollment.controller.js:25-33` — awaits the service and responds

Steps:
1. Authenticate as a student and send a valid complete-lesson request for your enrollment while the database write is delayed or fails.
2. Observe the HTTP response before the write is acknowledged, then read the enrollment again.

## 3. Expected vs. Actual Result
**Expected:** Wait for the save to finish and report its failure instead of returning success for an unpersisted update.
**Actual:** `enrollment.save()` is started without `await`; the service returns immediately, allowing the controller to respond with HTTP 200 before persistence succeeds. A later save rejection is not caught by the controller.

## 4. Severity & Evidence
**Severity:** Medium — the client can be told progress was saved when the database did not persist it.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The service does not await or handle the promise returned by `enrollment.save()`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/enrollments/<enroll-id>/complete-lesson` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: student
- Capture: HTTP 200 response followed by a read showing the progress update was not persisted after the save failed
- Also capture: code at `backend/src/services/enrollment.service.js:60-62`
- Save as: `bugs/evidence/BUG-011-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The service invokes `save()` without awaiting or attaching a rejection handler, then returns; the controller awaits only the service result.
**Status:** Unresolved