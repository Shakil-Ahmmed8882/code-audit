# BUG-048 — Backend Env Example Omits Required Vars

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Docs/Config | Backend | Unresolved |

## 1. Bug ID & Title
BUG-048 — Backend Env Example Omits Required Vars

## 2. Location & Steps to Reproduce
**Page / feature:** Backend local setup
**Code:** `backend/README.md:37` — directs setup to `.env.example`; `backend/.env.example:1-8` — contains only the frontend API URL; `backend/server.js:9-17` and `backend/src/config/db.js:20-21` — startup requires a database URI; `backend/src/utils/generateToken.js:5-6` — token signing requires `JWT_SECRET`.

Steps:
1. Follow backend README installation step 4 and create `.env` from the backend `.env.example`.
2. Run `npm run dev`.
3. Observe the database connection failure; the server never reaches `app.listen`.

## 3. Expected vs. Actual Result
**Expected:** The backend example includes the required backend variables, or clearly points to a complete backend-specific configuration.
**Actual:** The sample is the frontend template and defines only `VITE_API_BASE_URL`. `connectDB()` throws when `MONGODB_URI`/`MONGO_URI` is absent, so startup does not listen; `JWT_SECRET` is also absent for token signing.

## 4. Severity & Evidence
**Severity:** Medium — a workaround is to copy the variables from the README manually.  **Priority:** P3
**Evidence:** TODO
**Root cause:** `backend/.env.example` was copied from the frontend example instead of listing the backend runtime requirements.

**Where to look / Screenshot to take:**
- URL: `backend/README.md` and `.env.example` — viewport: desktop 1280
- Logged in as: N/A (local setup)
- Capture: the sample's missing database/JWT settings and startup output showing the missing database URI
- Also capture: code at `backend/src/config/db.js:20-21` and `server.js:9-17`
- Save as: `bugs/evidence/BUG-048-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The sample omits both required backend settings; `connectDB()` throws without a URI and `server.js` calls `app.listen` only after a successful connection.
**Status:** Unresolved
