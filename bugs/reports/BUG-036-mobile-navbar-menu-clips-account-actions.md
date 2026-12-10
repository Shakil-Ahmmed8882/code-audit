# BUG-036 — Mobile Navbar Menu Clips Account Actions

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-036 — Mobile Navbar Menu Clips Account Actions

## 2. Location & Steps to Reproduce
**Page / feature:** Mobile navbar menu
**Code:** `frontend/src/components/shared/Navbar.jsx:137-143` — the dropdown is capped at `max-h-32` and uses `overflow-hidden`.

Steps:
1. Open the site at a mobile viewport such as 375px wide.
2. Sign in and open the hamburger menu.
3. Observe that the list extends below the clipped dropdown and the lower account actions, including Logout, cannot be reached.

## 3. Expected vs. Actual Result
**Expected:** Every menu action remains visible or the menu can scroll to it.
**Actual:** The fixed 8rem maximum height and hidden overflow cut off menu items below the visible portion.

## 4. Severity & Evidence
**Severity:** Medium — mobile users cannot reach lower account actions such as Profile and Logout from the only mobile account menu. **Priority:** P3
**Evidence:** TODO
**Root cause:** The menu has a fixed maximum height and hides overflow instead of allowing the full content to be reached.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/` — viewport: mobile 375
- Logged in as: student or admin
- Capture: the open hamburger menu with the lower account actions clipped
- Also capture: code at `frontend/src/components/shared/Navbar.jsx:137-143`
- Save as: `bugs/evidence/BUG-036-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The dropdown has `max-h-32 overflow-hidden` while it contains multiple account items.
**Status:** Unresolved