# BUG-033 — Live Class Time Displays in UTC Clock Time

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-033 — Live Class Time Displays in UTC Clock Time

## 2. Location & Steps to Reproduce
**Page / feature:** Create or edit a course live-class schedule
**Code:** `frontend/src/pages/admin/pages/CreateCourse.jsx:411,419` and `frontend/src/pages/admin/pages/EditCourse.jsx:437,445`.

Steps:
1. In a browser set to a non-UTC time zone, add a live class and enter a local time such as 14:00 in the `datetime-local` field.
2. Observe the field after its state updates; the displayed clock time shifts by the browser's UTC offset.
3. Open an existing live-class schedule for editing and observe the same UTC clock-time display.

## 3. Expected vs. Actual Result
**Expected:** The field continues to display the local date and time the admin selected or the existing schedule represents.
**Actual:** The value is converted to an ISO UTC string, then its UTC clock portion is supplied to a timezone-less `datetime-local` input, so the displayed time is offset from local time.

## 4. Severity & Evidence
**Severity:** Low — the schedule is displayed at a misleading local clock time in course forms. **Priority:** P4
**Evidence:** TODO
**Root cause:** The form stores an ISO timestamp and renders it with `toISOString().slice(0, 16)`, which formats UTC clock fields for a local-time input.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin/courses/create` or `/admin/courses/edit/:id` — viewport: desktop 1280
- Logged in as: admin in a non-UTC time zone
- Capture: the selected local time before the state update and the shifted `datetime-local` value afterward
- Also capture: code at the cited CreateCourse and EditCourse lines
- Save as: `bugs/evidence/BUG-033-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. `datetime-local` values are local clock strings, while the render path slices UTC clock fields from an ISO timestamp.
**Status:** Unresolved