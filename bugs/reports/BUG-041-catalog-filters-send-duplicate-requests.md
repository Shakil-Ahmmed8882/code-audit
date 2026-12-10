# BUG-041 — Catalog Filters Send Duplicate Requests After Pagination

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Performance | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-041 — Catalog Filters Send Duplicate Requests After Pagination

## 2. Location & Steps to Reproduce
**Page / feature:** Public course catalog search and filters
**Code:** `frontend/src/components/CourseCard/CoursesSection.jsx:48-62` — the fetch effect runs on filter changes, while a second effect resets the page; search submission also calls `fetchCourses` directly at lines 53-57.

Steps:
1. Open `/courses` and navigate to page 2.
2. Submit a search or change a category/sort filter.
3. Observe two `GET /api/courses` requests: one uses the old page number and another uses page 1 after the reset.

## 3. Expected vs. Actual Result
**Expected:** A single request loads the active filters from page 1.
**Actual:** The immediate fetch uses the old page while the page reset triggers another fetch; whichever response finishes last can overwrite the intended results.

## 4. Severity & Evidence
**Severity:** Low — filter changes after pagination waste a request and can briefly or finally show results from the stale page. **Priority:** P4
**Evidence:** TODO
**Root cause:** Filtering, page reset, and manual search submission each initiate fetching independently.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: desktop 1280
- Logged in as: guest
- Capture: Network entries after changing a filter from page 2, showing the old-page and page-1 requests
- Also capture: code at `frontend/src/components/CourseCard/CoursesSection.jsx:48-62`
- Save as: `bugs/evidence/BUG-041-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. Filter changes reset `page` in one effect and fetch from another effect that also depends on `page`.
**Status:** Unresolved