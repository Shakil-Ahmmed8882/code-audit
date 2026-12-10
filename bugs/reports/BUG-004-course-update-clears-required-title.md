# BUG-004 — Course Update Clears Required Title

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Validation | Backend | Unresolved |

## 1. Bug ID & Title
BUG-004 — Course Update Clears Required Title

## 2. Location & Steps to Reproduce
**Page / feature:** Admin course edit API `PATCH /api/admin/courses/:id`
**Code:** `backend/src/routes/admin.routes.js:10` — protected update route; `backend/src/controllers/admin.controller.js:14-17` — passes the request body; `backend/src/services/admin.service.js:13-16` — update query; `backend/src/models/Course.js:33` — required title

Steps:
1. Authenticate as an admin and choose an existing course.
2. Send `PATCH /api/admin/courses/<id>` with body `{"title": null}`.
3. Inspect the response and stored course.

## 3. Expected vs. Actual Result
**Expected:** Reject the update because `title` is required.
**Actual:** The update query does not enable Mongoose update validators, so it stores and returns a course with `title: null`.

## 4. Severity & Evidence
**Severity:** Medium — an admin update can persist invalid course data and break course displays.  **Priority:** P3
**Evidence:** TODO
**Root cause:** `findByIdAndUpdate` is called with `{ new: true }` only; Mongoose update validators are off by default, and there is no request validation on this route.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/admin/courses/<id>` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: admin
- Capture: PATCH request with `{"title": null}` and the response containing `title: null`
- Also capture: code at `backend/src/services/admin.service.js:13-16`
- Save as: `bugs/evidence/BUG-004-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The route passes the body directly to `findByIdAndUpdate`; the Course schema marks `title` required, but update validators are not enabled.
**Status:** Unresolved