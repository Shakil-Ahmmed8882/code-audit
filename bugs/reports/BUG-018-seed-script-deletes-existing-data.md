# BUG-018 — Seed Script Deletes Existing Data

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Critical | P1 | Backend/DB | Backend | Unresolved |

## 1. Bug ID & Title
BUG-018 — Seed Script Deletes Existing Data

## 2. Location & Steps to Reproduce
**Page / feature:** Backend seed script `node seed.js`
**Code:** `backend/seed.js:12-22` — connects to the configured database and deletes records from five collections before seeding fixtures

Steps:
1. Point the seed script's database configuration at a non-empty database.
2. Run `node seed.js`.
3. Inspect the users, courses, enrollments, quiz submissions, and assignment submissions.

## 3. Expected vs. Actual Result
**Expected:** Refuse to run against a non-development database or preserve existing records unless an explicit destructive reset is requested.
**Actual:** Every run unconditionally deletes all records from `User`, `Course`, `Enrollment`, `QuizSubmission`, and `AssignmentSubmission`, then creates a small fixture dataset.

## 4. Severity & Evidence
**Severity:** Critical — running the seed script against a populated database destroys real user and course data.  **Priority:** P1
**Evidence:** TODO
**Root cause:** The seed function calls `deleteMany({})` on every application collection without an environment guard or confirmation.

**Where to look / Screenshot to take:**
- URL: N/A — backend seed command `node seed.js`; viewport: desktop 1280 (terminal and database console)
- Logged in as: database operator
- Capture: collection counts before and after the seed run; redact connection details and credentials
- Also capture: code at `backend/seed.js:17-22`
- Save as: `bugs/evidence/BUG-018-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced. Static review only: the seed function deletes every record in five collections before creating fixtures. The script was not run.
**Status:** Unresolved