# BUG-042 — Admin Route Fetches Identity Multiple Times

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Performance | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-042 — Admin Route Fetches Identity Multiple Times

## 2. Location & Steps to Reproduce
**Page / feature:** Initial load of a protected admin route
**Code:** `Navbar.jsx:25-37`, `ProtectedRoute.jsx:10-25`, and `AdminDashboard.jsx:15-25` each call `getMe()` independently; `/admin` nests the dashboard inside the protected route (`App.jsx:72-80`).

Steps:
1. Open `/admin` with a valid token already stored.
2. Observe the Network panel for `GET /api/auth/me`.
3. The navbar and route guard request identity on mount; after the guard allows the route, the admin dashboard requests identity again.

## 3. Expected vs. Actual Result
**Expected:** The current user is fetched once and shared by the navbar, route guard, and dashboard.
**Actual:** The initial admin load sends three identical identity requests.

## 4. Severity & Evidence
**Severity:** Low — each admin route load adds redundant round trips and server work. **Priority:** P4
**Evidence:** TODO
**Root cause:** Three mounted components own separate identity fetches rather than sharing one cached result.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin` — viewport: desktop 1280
- Logged in as: admin with a valid stored token
- Capture: three `GET /api/auth/me` entries during initial route load
- Also capture: code at the cited Navbar, ProtectedRoute, AdminDashboard, and App.jsx lines
- Save as: `bugs/evidence/BUG-042-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. Each of the three mounted components calls the same `getMe` service.
**Status:** Unresolved