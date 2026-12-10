# BUG-023 — Every Course Shows a 4.9 Rating

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | Data | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-023 — Every Course Shows a 4.9 Rating

## 2. Location & Steps to Reproduce
**Page / feature:** Public course cards on `/courses` and the home preview
**Code:** `frontend/src/components/CourseCard/CourseCard.jsx:21-23` — rating display

Steps:
1. Open the course list or home page.
2. Compare the rating shown on multiple course cards.

## 3. Expected vs. Actual Result
**Expected:** Show each course's actual rating or omit the rating when none is available.
**Actual:** Every card displays the hard-coded value `4.9`, independent of the course.

## 4. Severity & Evidence
**Severity:** Low — the public catalog presents a fabricated rating as course data.  **Priority:** P4
**Evidence:** TODO
**Root cause:** The card renders a literal `4.9`; the course model has no rating field.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: desktop 1280
- Logged in as: guest
- Capture: two or more different course cards, each showing the same 4.9 rating
- Also capture: code at `frontend/src/components/CourseCard/CourseCard.jsx:21-23`
- Save as: `bugs/evidence/BUG-023-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The component renders a fixed rating literal for every course.
**Status:** Unresolved