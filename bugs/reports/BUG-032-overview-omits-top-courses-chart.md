# BUG-032 — Overview Omits the Top Courses Chart

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Data | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-032 — Overview Omits the Top Courses Chart

## 2. Location & Steps to Reproduce
**Page / feature:** Admin dashboard overview
**Code:** `frontend/src/pages/admin/pages/AdminOverview.jsx:135-139` — overview reads `analytics.topCourses`, `courseTitle`, and `count`; the analytics response uses `enrollmentsByCourse`, `courseName`, and `enrollments` (`backend/src/services/admin.service.js:171-174`).

Steps:
1. Open `/admin` when the system has one or more course enrollments.
2. Observe that no **Top Courses by Enrollments** chart appears in the overview, even though the analytics API returns the grouped course enrollment rows.

## 3. Expected vs. Actual Result
**Expected:** The overview shows the top enrolled courses returned by the analytics endpoint.
**Actual:** `analytics.topCourses` is undefined, so `courseEnrollmentData` becomes an empty array and the chart is not rendered.

## 4. Severity & Evidence
**Severity:** Low — this removes one overview chart; the dedicated Analytics page displays the same API data. **Priority:** P4
**Evidence:** TODO
**Root cause:** The overview reads field names that do not match the analytics response shape.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin` — viewport: desktop 1280
- Logged in as: admin
- Capture: analytics response containing course enrollment rows and the overview without the top courses chart
- Also capture: code at `frontend/src/pages/admin/pages/AdminOverview.jsx:135-139`
- Save as: `bugs/evidence/BUG-032-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The frontend property names differ from the backend analytics response fields.
**Status:** Unresolved