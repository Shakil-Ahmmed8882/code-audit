# BUG-007 — Analytics Window Includes 31 Days

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Backend | Unresolved |

## 1. Bug ID & Title
BUG-007 — Analytics Window Includes 31 Days

## 2. Location & Steps to Reproduce
**Page / feature:** Admin analytics API `GET /api/admin/analytics`
**Code:** `backend/src/routes/admin.routes.js:24` — analytics route; `backend/src/services/admin.service.js:96-104` — query start; `backend/src/services/admin.service.js:113-129` — 30 chart buckets; `backend/src/services/admin.service.js:179` — count

Steps:
1. Have an enrollment created at the start of the local calendar date 30 days before the analytics request, with no enrollments in the following 30 chart dates.
2. Request `GET /api/admin/analytics`.
3. Compare `stats.enrollmentsLast30Days` with the sum of `chartData[].enrollments`.

## 3. Expected vs. Actual Result
**Expected:** The last-30-days total covers the same 30 dates represented by the chart.
**Actual:** The query starts at midnight 30 days before today, while the chart loop emits only today and the prior 29 dates. The extra cutoff-date enrollment is counted in `enrollmentsLast30Days` but omitted from `chartData`.

## 4. Severity & Evidence
**Severity:** Medium — the analytics summary and chart can report different totals for the same stated period.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The query cutoff uses `today - 30` calendar days, but the chart generates 30 points from `today - 29` through today.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/admin/analytics` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: admin
- Capture: response where `stats.enrollmentsLast30Days` includes the cutoff-date enrollment but the 30 chart buckets do not
- Also capture: code at `backend/src/services/admin.service.js:98-100` and `115-129`
- Save as: `bugs/evidence/BUG-007-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The query includes records from the local date 30 days ago; the chart loop creates 30 date points starting at 29 days ago.
**Status:** Unresolved