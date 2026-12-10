# BUG-043 — Student Dashboard Fetches Enrollments Twice

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Performance | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-043 — Student Dashboard Fetches Enrollments Twice

## 2. Location & Steps to Reproduce
**Page / feature:** Initial load of `/student`
**Code:** `frontend/src/layouts/MainLayout.jsx:19-22` and `frontend/src/pages/student/StudentDashboard.jsx:21-23` both dispatch `fetchMyEnrollments()`.

Steps:
1. Open `/student` with a valid stored token.
2. Observe the Network panel during initial load.
3. Both mounted effects request `GET /api/enrollments/my`.

## 3. Expected vs. Actual Result
**Expected:** The app loads the user's enrollments once and shares the result with the dashboard.
**Actual:** Two identical enrollment requests are sent on the same page load.

## 4. Severity & Evidence
**Severity:** Low — the duplicate fetch adds network and database work on a core student page. **Priority:** P4
**Evidence:** TODO
**Root cause:** Both the shared layout and the page component fetch the same enrollment collection on mount.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/student` — viewport: desktop 1280
- Logged in as: student with a valid stored token
- Capture: two `GET /api/enrollments/my` entries during initial page load
- Also capture: code at the cited MainLayout and StudentDashboard lines
- Save as: `bugs/evidence/BUG-043-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. Both components dispatch the same enrollment thunk during initial page load.
**Status:** Unresolved