# BUG-037 — Course Player Video Uses Fixed Portrait Dimensions

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| Medium | P3 | UI/UX | Frontend | Unresolved |

## 1. Bug ID & Title
BUG-037 — Course Player Video Uses Fixed Portrait Dimensions

## 2. Location & Steps to Reproduce
**Page / feature:** Course Player video embed
**Code:** `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:143-150` — the iframe is always 300px wide and 700px high.

Steps:
1. Open a lesson with a video at a 375px mobile viewport, then at a 1280px desktop viewport.
2. Observe that the embedded player remains 300 by 700 pixels at both widths instead of fitting its video container.

## 3. Expected vs. Actual Result
**Expected:** The video player fits the available content width and keeps a video-shaped aspect ratio.
**Actual:** The fixed 300×700 iframe renders a narrow, portrait-shaped viewing area on both mobile and desktop.

## 4. Severity & Evidence
**Severity:** Medium — the primary lesson media is constrained to an unusually narrow, tall area, making it difficult to watch. **Priority:** P3
**Evidence:** TODO
**Root cause:** The iframe uses fixed pixel dimensions without responsive sizing or an aspect ratio.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5173/courses/:id/player` — viewport: mobile 375 and desktop 1280
- Logged in as: enrolled student
- Capture: the video iframe occupying a narrow 300×700 area beside or within the lesson content
- Also capture: code at `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:143-150`
- Save as: `bugs/evidence/BUG-037-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. The iframe dimensions are fixed to 300px by 700px at every viewport size.
**Status:** Unresolved