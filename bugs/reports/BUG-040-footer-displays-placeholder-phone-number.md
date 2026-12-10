# BUG-040 — Footer Displays a Placeholder Phone Number

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-040 — Footer Displays a Placeholder Phone Number

## 2. Location & Steps to Reproduce
**Page / feature:** Site footer contact details
**Code:** `frontend/src/components/shared/Footer.jsx:47-50`.

Steps:
1. Open any page and scroll to the footer.
2. Observe the phone contact displayed as `+880 1XXXXXXXXX`.

## 3. Expected vs. Actual Result
**Expected:** The footer shows a usable support number or omits the phone contact.
**Actual:** The displayed number contains placeholder X characters and cannot be called.

## 4. Severity & Evidence
**Severity:** Low — users who try to call the listed support number cannot reach the business. **Priority:** P4
**Evidence:** TODO
**Root cause:** A placeholder phone value is rendered as a live contact detail.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/` — viewport: desktop 1280
- Logged in as: guest
- Capture: the footer's Phone row with the placeholder number
- Also capture: code at `frontend/src/components/shared/Footer.jsx:47-50`
- Save as: `bugs/evidence/BUG-040-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The footer renders the literal placeholder number.
**Status:** Unresolved