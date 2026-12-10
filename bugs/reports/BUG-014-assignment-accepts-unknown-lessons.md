# BUG-014 — Assignment Accepts Unknown Lessons

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Validation | Backend | Unresolved |

## 1. Bug ID & Title
BUG-014 — Assignment Accepts Unknown Lessons

## 2. Location & Steps to Reproduce
**Page / feature:** Assignment API `POST /api/assignments/submit`
**Code:** `backend/src/routes/assignment.routes.js:5` — authenticated submit route; `backend/src/controllers/assignment.controller.js:3-9` — forwards payload; `backend/src/services/assignment.service.js:4-17` — checks enrollment then creates; `backend/src/models/Course.js:5-19` — lessons and optional assignment prompt

Steps:
1. Authenticate as a student enrolled in a course.
2. Submit an assignment with that `courseId`, a valid ObjectId not present in the course syllabus as `lessonId`, `answerType: "text"`, and an answer.
3. Inspect the response or admin assignment list.

## 3. Expected vs. Actual Result
**Expected:** Reject a submission unless the lesson exists in the course and has an assignment prompt.
**Actual:** The service checks only enrollment and creates the submission; the unknown lesson is saved and later cannot be matched to a course lesson.

## 4. Severity & Evidence
**Severity:** Medium — invalid submissions enter the grading queue and cannot be tied to an assignment prompt.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The service never loads the course or validates `lessonId` against its syllabus before creating the submission.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/assignments/submit` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: student enrolled in the course
- Capture: request with a non-course lesson ID and the created submission response
- Also capture: code at `backend/src/services/assignment.service.js:4-19`
- Save as: `bugs/evidence/BUG-014-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The service verifies enrollment but creates a submission without loading the Course or checking its lesson IDs or assignment prompts.
**Status:** Unresolved