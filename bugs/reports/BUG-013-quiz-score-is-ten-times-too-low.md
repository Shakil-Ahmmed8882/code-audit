# BUG-013 — Quiz Score Is Ten Times Too Low

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Data | Backend | Unresolved |

## 1. Bug ID & Title
BUG-013 — Quiz Score Is Ten Times Too Low

## 2. Location & Steps to Reproduce
**Page / feature:** Quiz API `POST /api/quizzes/submit`
**Code:** `backend/src/routes/quiz.routes.js:5` — submit route; `backend/src/controllers/quiz.controller.js:3-9` — handler; `backend/src/services/quiz.service.js:27-35` — score calculation

Steps:
1. Authenticate as an enrolled student and choose a lesson quiz with two questions.
2. Submit the correct option index for both questions.
3. Inspect the response and saved score.

## 3. Expected vs. Actual Result
**Expected:** A fully correct quiz returns 100 percent.
**Actual:** The service calculates `(score / total) * 10`, so a perfect two-question attempt returns `percent: 10` instead of `100`.

## 4. Severity & Evidence
**Severity:** High — quiz results and student performance stats report a substantially wrong score.  **Priority:** P2
**Evidence:** TODO
**Root cause:** The percent calculation multiplies by 10 instead of 100.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/quizzes/submit` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: student enrolled in the course
- Capture: all-correct quiz submission and response showing `score: 2`, `total: 2`, `percent: 10`
- Also capture: code at `backend/src/services/quiz.service.js:32-35`
- Save as: `bugs/evidence/BUG-013-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The score is divided by the question count and multiplied by 10, so a perfect attempt yields 10.
**Status:** Unresolved