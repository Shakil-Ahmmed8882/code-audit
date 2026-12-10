# BUG-047 — Analytics Date Query Has No CreatedAt Index

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Backend/DB | Backend | Unresolved |

## 1. Bug ID & Title
BUG-047 — Analytics Date Query Has No CreatedAt Index

## 2. Location & Steps to Reproduce
**Page / feature:** Admin analytics enrollment trend
**Code:** `backend/src/services/admin.service.js:98-104` filters and sorts enrollments by `createdAt`; `backend/src/models/Enrollment.js:3-18` declares only a compound index on `student` and `course`.

Steps:
1. Accumulate a large enrollment collection.
2. Open `/admin` or `/admin/analytics`.
3. Observe the last-30-days trend query filtering and sorting the collection on `createdAt`, which has no supporting index.

## 3. Expected vs. Actual Result
**Expected:** The recent-enrollment query retrieves and sorts the last 30 days efficiently as the collection grows.
**Actual:** Without a `createdAt` index, the query must scan and sort enrollment records to build the chart.

## 4. Severity & Evidence
**Severity:** Medium — every dashboard analytics load adds increasing database work as enrollment history grows. **Priority:** P3
**Evidence:** TODO
**Root cause:** The analytics query filters and sorts by `createdAt`, but the Enrollment schema indexes only `(student, course)`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin/analytics` — viewport: desktop 1280
- Logged in as: admin
- Capture: the analytics request duration with a large enrollment history
- Also capture: code at `admin.service.js:98-104` and `Enrollment.js:3-18`
- Save as: `bugs/evidence/BUG-047-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The date query uses a field without a declared supporting index.
**Status:** Unresolved