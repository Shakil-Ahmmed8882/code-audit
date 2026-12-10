# BUG-021 — Login Stores Token Under Wrong Key

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Auth | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-021 — Login Stores Token Under Wrong Key

## 2. Location & Steps to Reproduce
**Page / feature:** Login form and subsequent protected API requests
**Code:** `frontend/src/pages/Login/Login.jsx:22-32` — saves the login token; `frontend/src/utils/auth.js:1-3` — storage key helpers; `frontend/src/services/api.js:8-15` — reads the token for requests; `frontend/src/routes/ProtectedRoute.jsx:6-8` — reads the token for route access

Steps:
1. Submit valid credentials and receive a successful login response.
2. Inspect local storage, then navigate to `/student` or make an authenticated API request.
3. Observe the redirect or request headers.

## 3. Expected vs. Actual Result
**Expected:** The token saved after login is the same token read by route guards, API requests, and logout.
**Actual:** `saveToken` writes `user_token`, while `getToken` reads `token`. The normal login flow therefore stores a token the guard and Axios interceptor cannot find; the protected route redirects to `/login` and requests omit Authorization.

## 4. Severity & Evidence
**Severity:** High — a successful login cannot establish a usable authenticated session in the frontend.  **Priority:** P2
**Evidence:** TODO
**Root cause:** The localStorage key differs between `saveToken` and `getToken`/`clearToken`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/login` — viewport: desktop 1280
- Logged in as: guest with valid credentials
- Capture: successful login, the `user_token` storage entry, and the redirect or protected request without Authorization
- Also capture: code at `frontend/src/utils/auth.js:1-3`
- Save as: `bugs/evidence/BUG-021-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The login page calls `saveToken`; the helper writes `user_token`, while the guard and request interceptor call `getToken`, which reads `token`.
**Status:** Unresolved