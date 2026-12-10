# BUG-039 — Mobile Admin Menu Overlaps Page Content

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-039 — Mobile Admin Menu Overlaps Page Content

## 2. Location & Steps to Reproduce
**Page / feature:** Admin pages below the `lg` breakpoint
**Code:** `frontend/src/pages/admin/components/AdminSidebar.jsx:57-65` renders a fixed bar at `top-16`; `AdminDashboard.jsx:37-44` places it before the page content without reserving vertical space.

Steps:
1. Open `/admin` at a 375px or 768px viewport.
2. Observe the fixed Admin Menu bar at the same vertical position as the page heading and first content row.

## 3. Expected vs. Actual Result
**Expected:** The Admin Menu bar occupies its own space above page content.
**Actual:** The bar is fixed outside normal layout flow, so the heading and first content can render underneath it.

## 4. Severity & Evidence
**Severity:** Medium — the menu obscures the top of admin page content on mobile and tablet widths. **Priority:** P3
**Evidence:** TODO
**Root cause:** The mobile sidebar wrapper contains only a fixed-position menu bar, so it does not push the main content down.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/admin` — viewport: mobile 375 and tablet 768
- Logged in as: admin
- Capture: the fixed Admin Menu bar overlapping the page heading or first content row
- Also capture: code at `AdminSidebar.jsx:57-65` and `AdminDashboard.jsx:37-44`
- Save as: `bugs/evidence/BUG-039-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The mobile bar is fixed at the same offset below the sticky navbar and its wrapper reserves no layout height.
**Status:** Unresolved