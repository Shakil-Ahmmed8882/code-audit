# BUG-025 — Public Course API Exposes Quiz Answers

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Data | Both | Unresolved |

## 1. Bug ID & Title
BUG-025 — Public Course API Exposes Quiz Answers

## 2. Location & Steps to Reproduce
**Page / feature:** Public course details API `GET /api/courses/:id`
**Code:** `backend/src/routes/course.routes.js:7` — public route; `backend/src/services/course.service.js:61-65` — returns the full course; `backend/src/models/Course.js:12-17` — quiz `correctIndex`; `frontend/src/pages/CousrseDetails/CourseDetails.jsx:168-170` — hides syllabus from non-enrolled visitors

Steps:
1. As a guest, request `GET /api/courses/<course-id>`.
2. Inspect the JSON response for `syllabus[].lessons[].quiz[].correctIndex`.

## 3. Expected vs. Actual Result
**Expected:** A guest receives public course details without the restricted syllabus or correct quiz answers.
**Actual:** The unauthenticated endpoint returns the complete Course document, including the hidden syllabus and every quiz answer key, even though the public detail page says enrollment is required to view the syllabus.

## 4. Severity & Evidence
**Severity:** High — any visitor can retrieve quiz answer keys before enrolling or taking the quiz.  **Priority:** P2
**Evidence:** TODO
**Root cause:** The public course-by-ID service returns the full document without projecting or filtering restricted syllabus and answer-key fields.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/courses/<course-id>` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: guest
- Capture: response JSON containing quiz `correctIndex` values and the public page's enrollment-required message
- Also capture: code at `backend/src/services/course.service.js:61-65`
- Save as: `bugs/evidence/BUG-025-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The route is public and returns the full course; the model embeds correct quiz indices, while the page hides the syllabus from non-enrolled users.
**Status:** Unresolved