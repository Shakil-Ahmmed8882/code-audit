# BUG-029 — Catalog Filters Reject Example Values

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Both | Unresolved |

## 1. Bug ID & Title
BUG-029 — Catalog Filters Reject Example Values

## 2. Location & Steps to Reproduce
**Page / feature:** Public catalog category and tag filters
**Code:** `frontend/src/components/CourseCard/CoursesFilters.jsx:34-47` — example filter values; `backend/src/services/course.service.js:28-36` — exact, case-sensitive matching

Steps:
1. Open `/courses` with a course whose category is `Web Development`.
2. Type `web` into the Category filter, matching the field's example, or `react` into Tags for a course tagged `React`.
3. Observe the filtered results.

## 3. Expected vs. Actual Result
**Expected:** The example inputs match the corresponding category/tag values.
**Actual:** The category query requires an exact string and the tag query uses case-sensitive `$in`; the example values return no matching courses.

## 4. Severity & Evidence
**Severity:** Medium — users following the filter examples can hide matching courses; entering exact case-sensitive values is a workaround.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The UI suggests partial/lowercase values, but the API filters with exact string equality and case-sensitive membership.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: desktop 1280
- Logged in as: guest
- Capture: Category set to `web` (or Tags set to `react`) and the empty results despite matching stored values
- Also capture: code at `backend/src/services/course.service.js:28-36`
- Save as: `bugs/evidence/BUG-029-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The interface examples are partial/lowercase, while backend category equality and tag membership comparisons are exact and case-sensitive.
**Status:** Unresolved