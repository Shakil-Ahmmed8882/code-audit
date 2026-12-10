# BUG-002 — Bcrypt Passwords Cannot Log In

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Auth | Backend | Unresolved |

## 1. Bug ID & Title
BUG-002 — Bcrypt Passwords Cannot Log In

## 2. Location & Steps to Reproduce
**Page / feature:** Auth API `POST /api/auth/register` followed by `POST /api/auth/login`
**Code:** `backend/src/services/auth.service.js:12` — password hashing; `backend/src/services/auth.service.js:39-41` — password comparison; `backend/src/controllers/auth.controller.js:18-20` — login error response

Steps:
1. Register a new account with a valid email and password, for example `student@example.com` / `course123`.
2. Log in with the same email and plaintext password.
3. Observe the login response.

## 3. Expected vs. Actual Result
**Expected:** Login compares the supplied plaintext password with the stored bcrypt hash and returns a token for matching credentials.
**Actual:** Registration stores a bcrypt hash, but login compares the plaintext password directly to that hash. The comparison is false, so login returns HTTP 400 with `Invalid email or password` for the newly registered account.

## 4. Severity & Evidence
**Severity:** High — users registered through the API cannot log in.  **Priority:** P2
**Evidence:** TODO
**Root cause:** `auth.service.login` uses strict equality instead of bcrypt's password comparison function.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/auth/register`, then `POST /api/auth/login` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: guest
- Capture: successful registration followed by the login request with the same credentials and its HTTP 400 response
- Also capture: code at `backend/src/services/auth.service.js:39-41`
- Save as: `bugs/evidence/BUG-002-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The register path hashes the password with bcrypt; the login path compares the submitted plaintext to the stored hash using `===`.
**Status:** Unresolved