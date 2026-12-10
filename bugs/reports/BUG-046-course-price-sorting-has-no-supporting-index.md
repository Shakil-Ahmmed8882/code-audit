# BUG-046 — Course Price Sorting Has No Supporting Index

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Performance | Backend | Unresolved |

## 1. Bug ID & Title
BUG-046 — Course Price Sorting Has No Supporting Index

## 2. Location & Steps to Reproduce
**Page / feature:** Public catalog price sorting
**Code:** `backend/src/services/course.service.js:39-49` sorts by `price` for `price_asc` and `price_desc`; `backend/src/models/Course.js:31-39` does not index `price`.

Steps:
1. Build a large catalog and open `/courses`.
2. Select price ascending or descending.
3. Observe the catalog query sorting matching course documents by an unindexed field before returning the requested page.

## 3. Expected vs. Actual Result
**Expected:** Price-sorted catalog pages remain responsive as the catalog grows.
**Actual:** MongoDB cannot use a `price` index for the sort, so it must sort the matching result set before applying pagination.

## 4. Severity & Evidence
**Severity:** Medium — price sorting adds increasing database work for a growing catalog. **Priority:** P3
**Evidence:** TODO
**Root cause:** The catalog supports two price sort modes, but the Course schema has no index on `price`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: desktop 1280
- Logged in as: guest
- Capture: Network entries and query duration for a price-sorted catalog with many courses
- Also capture: code at `course.service.js:39-49` and `Course.js:31-39`
- Save as: `bugs/evidence/BUG-046-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. Price sort is implemented without a schema index on `price`.
**Status:** Unresolved