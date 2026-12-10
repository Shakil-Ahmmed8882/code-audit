# BUG-034 — Failed Course Creation Redirects Away From the Form

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Functional | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-034 — Failed Course Creation Redirects Away From the Form

## 2. Location & Steps to Reproduce
**Page / feature:** Admin course creation
**Code:** `frontend/src/pages/admin/pages/CreateCourse.jsx:68-71`; the rejected thunk returns a string payload in `frontend/src/store/slices/adminSlice.js:10-13`.

Steps:
1. Fill out a new course, including a syllabus.
2. Submit while the create request is rejected, for example when the API returns a server error.
3. Wait 1.5 seconds and observe that the form navigates to `/admin/courses` even though creation failed.

## 3. Expected vs. Actual Result
**Expected:** A failed create keeps the admin on the form with entered course data and an error message.
**Actual:** The rejection payload is a string, so `result.payload?.message` is undefined; with the pre-request `error` value still null in the callback closure, the success condition passes and schedules navigation. The unsaved form data is lost.

## 4. Severity & Evidence
**Severity:** Low — a failed submission discards a potentially large syllabus form and requires the admin to re-enter it. **Priority:** P4
**Evidence:** TODO
**Root cause:** The handler checks a rejected thunk payload as if it were an object containing `message`, and uses the captured error state instead of the returned action status.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin/courses/create` — viewport: desktop 1280
- Logged in as: admin
- Capture: a rejected create, the redirect after 1.5 seconds, and the course error message on the destination page
- Also capture: code at `CreateCourse.jsx:68-71` and `adminSlice.js:10-13`
- Save as: `bugs/evidence/BUG-034-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The thunk rejection payload is a string and the handler schedules navigation when the captured error is null.
**Status:** Unresolved