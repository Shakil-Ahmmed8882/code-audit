# BUG-006 — Review Accepts Invalid Status

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Validation | Backend | Unresolved |

## 1. Bug ID & Title
BUG-006 — Review Accepts Invalid Status

## 2. Location & Steps to Reproduce
**Page / feature:** Admin assignment review API `PATCH /api/admin/assignments/:id/review`
**Code:** `backend/src/routes/admin.routes.js:17-22` — review route; `backend/src/controllers/admin.controller.js:53-60` — forwards the body; `backend/src/services/admin.service.js:76-90` — update query; `backend/src/models/AssignmentSubmission.js:12` — status enum

Steps:
1. Authenticate as an admin and choose an existing assignment submission.
2. Send `PATCH /api/admin/assignments/<id>/review` with body `{"status": "pending"}`.
3. Inspect the response and stored submission.

## 3. Expected vs. Actual Result
**Expected:** Reject `pending`; the schema permits only `submitted` or `reviewed`.
**Actual:** The service writes the value through `findByIdAndUpdate` without enabling update validators, so the response and stored document can contain `status: "pending"`.

## 4. Severity & Evidence
**Severity:** Medium — an invalid review state can disrupt assignment review and status handling.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The route has no body validation, and the update query omits `runValidators: true`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/admin/assignments/<id>/review` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: admin
- Capture: PATCH request with `{"status": "pending"}` and the response containing that status
- Also capture: code at `backend/src/services/admin.service.js:76-90`
- Save as: `bugs/evidence/BUG-006-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The model defines a two-value enum; the service forwards arbitrary `status` values to `findByIdAndUpdate` with only `{ new: true }`. Mongoose update validators are off by default.
**Status:** Unresolved