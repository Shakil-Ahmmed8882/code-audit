# BUG-028 — All Navbar Links Look Active

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-028 — All Navbar Links Look Active

## 2. Location & Steps to Reproduce
**Page / feature:** Shared navbar on public routes
**Code:** `frontend/src/components/shared/Navbar.jsx:13-16` — active-link class callback

Steps:
1. Open `/courses` or any non-home route.
2. Inspect the visual state of the Home and Courses navigation links.

## 3. Expected vs. Actual Result
**Expected:** Only the link for the current route is styled as active.
**Actual:** Every link receives the active class because every browser pathname starts with `/`; Home and Courses appear active together on `/courses`.

## 4. Severity & Evidence
**Severity:** Low — the active navigation state is misleading on every route.  **Priority:** P4
**Evidence:** TODO
**Root cause:** The callback tests `window.location.pathname.startsWith("/")`, which is true for all app routes.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: desktop 1280
- Logged in as: guest
- Capture: Home and Courses links both styled as active
- Also capture: code at `frontend/src/components/shared/Navbar.jsx:13-16`
- Save as: `bugs/evidence/BUG-028-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The fallback pathname condition is true for every absolute route path.
**Status:** Unresolved