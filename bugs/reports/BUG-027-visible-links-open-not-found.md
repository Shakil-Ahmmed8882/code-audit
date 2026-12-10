# BUG-027 — Visible Links Open Not Found

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Functional | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-027 — Visible Links Open Not Found

## 2. Location & Steps to Reproduce
**Page / feature:** Footer About link and logged-in Profile link
**Code:** `frontend/src/components/shared/Footer.jsx:29-32` — `/about`; `frontend/src/components/shared/Navbar.jsx:117` — `/profile`; `frontend/src/App.jsx:95-97` — unmatched paths render NotFound

Steps:
1. Click About Us in the footer, or Profile in the logged-in avatar menu.
2. Observe the destination page.

## 3. Expected vs. Actual Result
**Expected:** Each visible navigation link opens its corresponding page.
**Actual:** Neither `/about` nor `/profile` has a route in `App.jsx`, so both links render the NotFound page.

## 4. Severity & Evidence
**Severity:** Low — two visible navigation choices lead to a dead end.  **Priority:** P4
**Evidence:** TODO
**Root cause:** The footer and navbar link to paths that are not registered in the router.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/about` or `http://localhost:5173/profile` — viewport: desktop 1280
- Logged in as: guest for About; student or admin for Profile
- Capture: click-through from the link to the NotFound page
- Also capture: code at `frontend/src/App.jsx:95-97`
- Save as: `bugs/evidence/BUG-027-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The router defines a wildcard NotFound route and has no `/about` or `/profile` route.
**Status:** Unresolved