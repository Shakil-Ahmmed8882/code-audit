# BUG-045 — Assignment History Queries Have No Supporting Index

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Backend/DB | Backend | Unresolved |

## 1. Bug ID & Title
BUG-045 — Assignment History Queries Have No Supporting Index

## 2. Location & Steps to Reproduce
**Page / feature:** Student assignment history and course statistics
**Code:** `backend/src/services/assignment.service.js:22-39` filters submissions by `student` and optionally `course`, then sorts by `createdAt`; `backend/src/models/AssignmentSubmission.js:3-18` declares no supporting indexes.

Steps:
1. Accumulate a large assignment-submission collection.
2. Load a student's submissions or expand a course's assignment statistics in the dashboard.
3. Observe that each query must scan and sort submissions without an index for its filter and sort fields.

## 3. Expected vs. Actual Result
**Expected:** Student history queries use indexes matching the student/course filters and creation-date ordering.
**Actual:** The service filters and sorts the unindexed submission collection, so response time grows with unrelated submissions as the collection grows.

## 4. Severity & Evidence
**Severity:** Medium — assignment history and per-course statistics become slower as all users submit more work. **Priority:** P3
**Evidence:** TODO
**Root cause:** The AssignmentSubmission schema has no indexes for `student`, `course`, or `createdAt`, despite repeated filtered and sorted queries on those fields.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/student` — viewport: desktop 1280
- Logged in as: student with assignment submissions
- Capture: the assignment history request and its increasing duration with a large submission collection
- Also capture: code at `assignment.service.js:22-39` and `AssignmentSubmission.js:3-18`
- Save as: `bugs/evidence/BUG-045-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. Repeated queries filter and sort fields that have no schema indexes.
**Status:** Unresolved