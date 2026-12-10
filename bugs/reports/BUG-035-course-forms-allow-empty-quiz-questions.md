# BUG-035 — Course Forms Allow Empty Quiz Questions

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Validation | Both | Unresolved |

## 1. Bug ID & Title
BUG-035 — Course Forms Allow Empty Quiz Questions

## 2. Location & Steps to Reproduce
**Page / feature:** Admin course create/edit syllabus quiz editor
**Code:** `frontend/src/pages/admin/pages/CreateCourse.jsx:567-603` and `frontend/src/pages/admin/pages/EditCourse.jsx:593-628`; quiz question and option inputs have no `required` validation. The corresponding Course schema fields are optional (`backend/src/models/Course.js:12-17`).

Steps:
1. Create or edit a course and add a lesson with a quiz question.
2. Leave the question and all four option fields blank, while filling the required course, lesson title, and video fields.
3. Submit the course and observe that the empty quiz entry is accepted.

## 3. Expected vs. Actual Result
**Expected:** An added quiz question requires a question and answer options before the course can be saved.
**Actual:** The form submits the empty question and options, and the Course schema accepts them; students receive a blank quiz item with no visible choices.

## 4. Severity & Evidence
**Severity:** Medium — a saved course can contain a quiz students cannot meaningfully answer. **Priority:** P3
**Evidence:** TODO
**Root cause:** The quiz text inputs are not marked required and the corresponding nested schema fields are optional.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin/courses/create` or `/admin/courses/edit/:id` — viewport: desktop 1280
- Logged in as: admin
- Capture: an added quiz item with blank question/options and the successful course save
- Also capture: code at the cited CreateCourse, EditCourse, and Course schema lines
- Save as: `bugs/evidence/BUG-035-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The quiz inputs lack required validation and the backend schema does not require these nested fields.
**Status:** Unresolved