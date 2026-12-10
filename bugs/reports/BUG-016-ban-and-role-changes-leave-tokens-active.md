# BUG-016 — Ban and Role Changes Leave Tokens Active

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Auth | Backend | Unresolved |

## 1. Bug ID & Title
BUG-016 — Ban and Role Changes Leave Tokens Active

## 2. Location & Steps to Reproduce
**Page / feature:** Admin user API `PATCH /api/users/:id/ban` or `PATCH /api/users/:id/role`, followed by a protected API request
**Code:** `backend/src/services/user.service.js:14-32` — persists role/ban changes; `backend/src/middlewares/authMiddleware.js:13-16` — trusts verified JWT claims; `backend/src/middlewares/adminMiddleware.js:3-7` — checks the token role; `backend/src/services/auth.service.js:35-44` — issues login tokens without checking `isBanned`

Steps:
1. Sign in as user B and retain the valid JWT.
2. As an admin, ban B or change B from `admin` to `student`.
3. With B's existing JWT, call a protected endpoint such as `GET /api/admin/analytics` after a role change, or `GET /api/enrollments/my` after a ban.

## 3. Expected vs. Actual Result
**Expected:** A ban blocks protected access, and a role change takes effect for subsequent requests.
**Actual:** The middleware verifies only the JWT and passes its old claims onward. A demoted admin keeps admin access until token expiry, and a banned user can continue using a valid token; login also does not reject banned accounts.

## 4. Severity & Evidence
**Severity:** High — account bans and admin demotions do not revoke the affected user's access.  **Priority:** P2
**Evidence:** TODO
**Root cause:** Authorization trusts role claims embedded in a 30-day token without loading the current user record or checking `isBanned`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/admin/analytics` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: user B with a JWT issued before the admin changed the account
- Capture: the role/ban change followed by a successful protected request using B's old token
- Also capture: code at `backend/src/middlewares/authMiddleware.js:13-16`
- Save as: `bugs/evidence/BUG-016-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. User updates persist to the database, but the auth middleware only verifies the token and assigns its decoded claims; the login service also does not test `isBanned`.
**Status:** Unresolved