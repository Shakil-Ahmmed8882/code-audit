# BUG-020 — Enrollment Fetch Stores Undefined State

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-020 — Enrollment Fetch Stores Undefined State

## 2. Location & Steps to Reproduce
**Page / feature:** Student enrollment state after `GET /api/enrollments/my`
**Code:** `frontend/src/store/slices/enrollmentSlice.js:18-29` — thunk returns `res.data`; `frontend/src/store/slices/enrollmentSlice.js:82-86` — fulfilled reducer; `frontend/src/services/enrollment.api.js:7-9` — request

Steps:
1. Dispatch `fetchMyEnrollments` for a student with enrollments.
2. Inspect `state.enrollment.enrollments` after the request succeeds.

## 3. Expected vs. Actual Result
**Expected:** Store the returned enrollment array.
**Actual:** The thunk returns the array as `action.payload`, but the reducer assigns `action.payload.data`, so `state.enrollment.enrollments` becomes `undefined`. Later enrollment reducers call `.push` or `.findIndex` on that value.

## 4. Severity & Evidence
**Severity:** Medium — successfully fetched enrollment data is discarded and later enrollment actions can fail on the undefined state.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The fulfilled reducer treats the thunk payload as an Axios response even though the thunk already returns `res.data`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/student` — viewport: desktop 1280
- Logged in as: student with at least one enrollment
- Capture: Redux state after `fetchMyEnrollments` succeeds, showing `enrollments` is undefined
- Also capture: code at `frontend/src/store/slices/enrollmentSlice.js:82-86`
- Save as: `bugs/evidence/BUG-020-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The API service returns an Axios response, the thunk returns `res.data`, and the reducer then reads `.data` from that returned payload.
**Status:** Unresolved