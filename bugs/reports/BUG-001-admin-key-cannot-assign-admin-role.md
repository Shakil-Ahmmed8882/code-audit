# BUG-001 — Admin Key Cannot Assign Admin Role

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Auth | Backend | Unresolved |

## 1. Bug ID & Title
BUG-001 — Admin Key Cannot Assign Admin Role

## 2. Location & Steps to Reproduce
**Page / feature:** Auth API `POST /api/auth/register`
**Code:** `backend/src/routes/auth.routes.js:9` — register route; `backend/src/validators/auth.validation.js:5-10` — registration schema; `backend/src/services/auth.service.js:8-20` — role assignment

Steps:
1. Submit a valid registration payload with the deployment's intended admin registration key in `adminKey`.
2. Inspect the returned `user.role`.

## 3. Expected vs. Actual Result
**Expected:** A valid admin registration key is checked and grants the admin role (or is rejected if invalid).
**Actual:** `adminKey` is accepted by validation but never checked or used; the service stores the new user with role `student`. A supplied `role: "admin"` is also omitted by the schema.

## 4. Severity & Evidence
**Severity:** Medium — admin accounts cannot be created through the registration flow; an existing admin or another provisioning route may be a workaround.  **Priority:** P3
**Evidence:** TODO
**Root cause:** `registerSchema` accepts `adminKey` but not `role`, and `auth.service.register` ignores its `adminKey` parameter and defaults the role to `student`.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/auth/register` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: guest
- Capture: registration request containing `adminKey` and the response showing `user.role: "student"`
- Also capture: code at `backend/src/services/auth.service.js:8-20`
- Save as: `bugs/evidence/BUG-001-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The route validates the body before the service; the accepted key is unused and the stored role is always `student` unless a `role` reaches the service, which this schema strips.
**Status:** Unresolved