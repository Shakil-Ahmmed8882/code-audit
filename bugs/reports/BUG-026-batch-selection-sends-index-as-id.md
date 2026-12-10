# BUG-026 — Batch Selection Sends an Index as ID

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | API | Both | Unresolved |

## 1. Bug ID & Title
BUG-026 — Batch Selection Sends an Index as ID

## 2. Location & Steps to Reproduce
**Page / feature:** Course detail enrollment with a selected batch
**Code:** `frontend/src/pages/CousrseDetails/CourseDetails.jsx:258-279` — uses the array index; `frontend/src/pages/CousrseDetails/CourseDetails.jsx:56-58` — submits the selected value; `frontend/src/services/enrollment.api.js:3-5` — sends it; `backend/src/models/Enrollment.js:7` — expects an ObjectId

Steps:
1. Open a course with batches and select the first batch.
2. Click Enroll Now and inspect the request body.
3. Observe the `batchId` value sent to the enrollment API.

## 3. Expected vs. Actual Result
**Expected:** Send the selected batch's ObjectId so it can be stored in the enrollment.
**Actual:** The UI sends the batch's array index as a string (for example, `"0"`), while the Enrollment schema requires an ObjectId. When enrollment creation reaches the model, the value fails ObjectId casting.

## 4. Severity & Evidence
**Severity:** Medium — enrollment with a selected batch cannot store the batch selection; enrolling without a batch is a workaround.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The frontend uses the array index as `batchId` even though each Mongoose batch subdocument has an `_id` and the enrollment field is an ObjectId.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses/<course-id>` — viewport: desktop 1280
- Logged in as: student not yet enrolled
- Capture: selected first batch and Network request body showing `batchId: "0"` (redact tokens)
- Also capture: code at `frontend/src/pages/CousrseDetails/CourseDetails.jsx:258-279`
- Save as: `bugs/evidence/BUG-026-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The client serializes the selected index, and the backend Enrollment schema casts `batchId` as ObjectId.
**Status:** Unresolved