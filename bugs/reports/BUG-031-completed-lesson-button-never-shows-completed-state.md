# BUG-031 — Completed Lesson Button Never Shows Completed State

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Functional | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-031 — Completed Lesson Button Never Shows Completed State

## 2. Location & Steps to Reproduce
**Page / feature:** Course Player lesson completion
**Code:** `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:153-159` — the button checks `completedLessons.includes(lesson)`.

Steps:
1. Open a course player lesson that has a video and is not yet complete.
2. Click **Mark as Complete** and wait for the completion request to return.
3. Observe the lesson marked complete in the lesson list, while the main button still says **Mark as Complete** and remains enabled.

## 3. Expected vs. Actual Result
**Expected:** The main button reflects the completed lesson state and is disabled after completion.
**Actual:** The sidebar shows the completion check, but the main button remains active with its pre-completion label.

## 4. Severity & Evidence
**Severity:** Low — the completion succeeds, but the player gives inconsistent status and permits a redundant click. **Priority:** P4
**Evidence:** TODO
**Root cause:** The code compares the lesson object with the completed lesson ID values, so the `includes` check never matches.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses/:id/player` — viewport: desktop 1280
- Logged in as: enrolled student
- Capture: the lesson list checkmark beside a lesson while the main button still reads **Mark as Complete**
- Also capture: code at `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:153-159`
- Save as: `bugs/evidence/BUG-031-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The button compares `lesson` with completed lesson IDs, whereas the sidebar checks `les._id`.
**Status:** Unresolved