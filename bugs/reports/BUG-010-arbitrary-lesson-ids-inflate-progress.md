# BUG-010 — Arbitrary Lesson IDs Inflate Progress

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Backend | Unresolved |

## 1. Bug ID & Title
BUG-010 — Arbitrary Lesson IDs Inflate Progress

## 2. Location & Steps to Reproduce
**Page / feature:** Enrollment API `PATCH /api/enrollments/:enrollId/complete-lesson`
**Code:** `backend/src/services/enrollment.service.js:36-58` — accepts and counts the lesson ID; `backend/src/models/Enrollment.js:9-12` — completed lesson IDs; `backend/src/models/Course.js:5-21` — course lesson IDs

Steps:
1. Enroll in a course with two lessons and obtain your enrollment ID.
2. Send the complete-lesson request with a valid ObjectId that is not one of that course's lesson IDs.
3. Inspect the returned progress percentage.

## 3. Expected vs. Actual Result
**Expected:** Reject lesson IDs that do not belong to the enrolled course.
**Actual:** The service adds the ID to `completedLessons` without checking the course syllabus, then counts it toward progress. Two distinct arbitrary IDs can mark a two-lesson course as 100% complete.

## 4. Severity & Evidence
**Severity:** Medium — the progress value can claim course completion without matching any actual lessons.  **Priority:** P3
**Evidence:** TODO
**Root cause:** `completeLesson` checks only for duplicates in the enrollment's completed-ID list; it never verifies the ID against that enrollment's course lessons.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/enrollments/<enroll-id>/complete-lesson` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: student, acting on own enrollment
- Capture: request with a non-course ObjectId and response showing the increased progress percentage
- Also capture: code at `backend/src/services/enrollment.service.js:45-58`
- Save as: `bugs/evidence/BUG-010-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The lesson ID is appended without a syllabus membership check, and every appended ID contributes to the completed count.
**Status:** Unresolved