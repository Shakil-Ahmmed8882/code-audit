# BUG-024 — Course Detail Price Is 100 Times Higher

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | Data | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-024 — Course Detail Price Is 100 Times Higher

## 2. Location & Steps to Reproduce
**Page / feature:** Public course card to course detail page
**Code:** `frontend/src/components/CourseCard/CourseCard.jsx:57-60` — card price; `frontend/src/pages/CousrseDetails/CourseDetails.jsx:110-116` — detail price

Steps:
1. Open `/courses` and note a course's displayed fee.
2. Open that course's Details page.
3. Compare the fee values.

## 3. Expected vs. Actual Result
**Expected:** The course detail page displays the same price as the course card.
**Actual:** The card displays `course.price`, but the detail page displays `course.price * 100`. A course priced at 5,000 is shown as 500,000 on its detail page.

## 4. Severity & Evidence
**Severity:** Medium — prospective students see a materially incorrect course fee on the purchase decision page.  **Priority:** P3
**Evidence:** TODO
**Root cause:** The detail component multiplies the stored price by 100 even though the same stored value is displayed directly on course cards.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses/<course-id>` — viewport: desktop 1280
- Logged in as: guest
- Capture: one course's card fee and its detail-page fee side by side
- Also capture: code at `frontend/src/pages/CousrseDetails/CourseDetails.jsx:110-116`
- Save as: `bugs/evidence/BUG-024-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The two components render the same API price differently; the detail page multiplies it by 100.
**Status:** Unresolved