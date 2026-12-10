# BUG-038 — Long Course Titles Are Clipped in Catalog Cards

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Low | P4 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-038 — Long Course Titles Are Clipped in Catalog Cards

## 2. Location & Steps to Reproduce
**Page / feature:** Public course catalog cards
**Code:** `frontend/src/components/CourseCard/CourseCard.jsx:8,35-37` — the title is forced to one line with visible overflow inside a card whose outer container clips overflow.

Steps:
1. Open `/courses` at a 375px mobile viewport.
2. Display a course with a title wider than the card, such as a long multi-clause course name.
3. Observe that the title does not wrap and its ending is clipped at the card edge.

## 3. Expected vs. Actual Result
**Expected:** Long titles wrap or truncate with a visible indication while staying within the card.
**Actual:** `whitespace-nowrap` prevents wrapping, and the card's `overflow-hidden` clips the overflowing title text.

## 4. Severity & Evidence
**Severity:** Low — long course names become unreadable in the catalog card. **Priority:** P4
**Evidence:** TODO
**Root cause:** The title is forced to one line without truncation while the parent card clips overflow.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses` — viewport: mobile 375
- Logged in as: guest
- Capture: a long course title cut off by the right edge of its card
- Also capture: code at `frontend/src/components/CourseCard/CourseCard.jsx:8,35-37`
- Save as: `bugs/evidence/BUG-038-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The heading cannot wrap and its parent card clips overflow.
**Status:** Unresolved