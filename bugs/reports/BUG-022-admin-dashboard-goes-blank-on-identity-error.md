# BUG-022 — Admin Dashboard Goes Blank on Identity Error

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Functional | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-022 — Admin Dashboard Goes Blank on Identity Error

## 2. Location & Steps to Reproduce
**Page / feature:** Admin route `/admin`
**Code:** `frontend/src/routes/ProtectedRoute.jsx:23-29` — allows through on failed check if a token exists; `frontend/src/pages/admin/components/AdminDashboard.jsx:15-24` — identity request failure; `frontend/src/routes/AdminRoute.jsx:3-6` — renders nothing when `me` is missing

Steps:
1. Keep a valid token and open `/admin` while the `/api/auth/me` request fails with a network error or server error.
2. Observe the page after the request finishes.

## 3. Expected vs. Actual Result
**Expected:** Show a retry/error state or redirect to a usable page when the identity request fails.
**Actual:** `ProtectedRoute` allows the request through because a token exists; `AdminDashboard` only logs the second request error and leaves `me` null; `AdminRoute` returns `null`, leaving the route blank.

## 4. Severity & Evidence
**Severity:** Medium — a transient identity/API failure leaves the admin route permanently blank with no recovery message.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The admin dashboard does not set an error state on `getMe` failure, and its route guard returns `null` for missing identity data.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin` — viewport: desktop 1280
- Logged in as: admin with a valid stored token, while `/api/auth/me` fails
- Capture: blank admin route after the failed identity request, plus the failed Network entry
- Also capture: code at `frontend/src/pages/admin/components/AdminDashboard.jsx:15-24`
- Save as: `bugs/evidence/BUG-022-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The failure handler logs only; `me` remains null and `AdminRoute` returns no content.
**Status:** Unresolved