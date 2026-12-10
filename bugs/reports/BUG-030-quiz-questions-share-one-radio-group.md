# BUG-030 — Quiz Questions Share One Radio Group

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Functional | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-030 — Quiz Questions Share One Radio Group

## 2. Location & Steps to Reproduce
**Page / feature:** Course Player quiz
**Code:** `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:769-778` — every question's radio inputs use the same `name`.

Steps:
1. Open a course player lesson with at least two quiz questions.
2. Select an option for the first question.
3. Select an option for the second question.
4. Observe that the first question's option is no longer visibly selected.

## 3. Expected vs. Actual Result
**Expected:** Each question keeps its own selected answer so the student can review the full quiz before submission.
**Actual:** The browser treats all quiz options as one radio group; selecting an option in another question clears the earlier visible selection.

## 4. Severity & Evidence
**Severity:** Medium — students cannot visually review selections across a multi-question quiz before submitting. **Priority:** P3
**Evidence:** TODO
**Root cause:** The input `name` is the same fixed string (`quiz-option`) for every question.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses/:id/player` — viewport: desktop 1280
- Logged in as: enrolled student
- Capture: a quiz with two questions after choosing an answer in each, showing the first selection cleared
- Also capture: code at `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:769-778`
- Save as: `bugs/evidence/BUG-030-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. All quiz radio inputs in the mapped questions share the same `name` value.
**Status:** Unresolved