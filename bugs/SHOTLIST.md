# Screenshot Shotlist

## POST /api/auth/register
- [ ] BUG-001 — desktop 1280, guest — capture registration request with `adminKey` and response role `student` → `evidence/BUG-001-1.png`
- [ ] BUG-002 — desktop 1280, guest — capture registration followed by login with the same credentials and HTTP 400 response → `evidence/BUG-002-1.png`

## GET /api/auth/me
- [ ] BUG-003 — desktop 1280, guest — capture malformed Bearer token request and HTTP 404 response → `evidence/BUG-003-1.png`
## PATCH /api/admin/courses/:id
- [ ] BUG-004 — desktop 1280, admin — capture update request with `title: null` and the returned null title → `evidence/BUG-004-1.png`
## GET /api/admin/assignments
- [ ] BUG-005 — desktop 1280, admin — capture a course-filtered request and a response containing a submission from another course → `evidence/BUG-005-1.png`
## PATCH /api/admin/assignments/:id/review
- [ ] BUG-006 — desktop 1280, admin — capture a review update with an out-of-enum status and the returned invalid value → `evidence/BUG-006-1.png`
## GET /api/admin/analytics
- [ ] BUG-007 — desktop 1280, admin — capture the summary count and 30 chart buckets that disagree at the cutoff date → `evidence/BUG-007-1.png`
## POST /api/enrollments/:courseId
- [ ] BUG-008 — desktop 1280, student — capture an enrollment attempt for an unjoined course and the HTTP 400 response → `evidence/BUG-008-1.png`
## PATCH /api/enrollments/:enrollId/complete-lesson
- [ ] BUG-009 — desktop 1280, student B — capture a progress update sent to student A enrollment → `evidence/BUG-009-1.png`
## PATCH /api/enrollments/:enrollId/complete-lesson
- [ ] BUG-010 — desktop 1280, student — capture a non-course lesson ID request and the inflated progress response → `evidence/BUG-010-1.png`
## PATCH /api/enrollments/:enrollId/complete-lesson
- [ ] BUG-011 — desktop 1280, student — capture HTTP 200 while a failed save leaves progress unchanged → `evidence/BUG-011-1.png`
## GET /api/courses
- [ ] BUG-012 — desktop 1280, guest — capture a search for `[` and the HTTP 400 response → `evidence/BUG-012-1.png`
## POST /api/quizzes/submit
- [ ] BUG-013 — desktop 1280, student — capture an all-correct quiz result showing only 10 percent → `evidence/BUG-013-1.png`
## POST /api/assignments/submit
- [ ] BUG-014 — desktop 1280, student — capture a submission for a lesson absent from the course syllabus → `evidence/BUG-014-1.png`
## DELETE /api/users/:id
- [ ] BUG-015 — desktop 1280, admin — capture a self-delete request with uppercase ObjectId letters and the successful response → `evidence/BUG-015-1.png`
## PATCH /api/users/:id/ban or /role
- [ ] BUG-016 — desktop 1280, admin and user B — capture an account state change and a successful request with the old token → `evidence/BUG-016-1.png`
## API request during DB outage
- [ ] BUG-017 — desktop 1280, guest — capture the production-style HTTP 500 body with raw error details redacted → `evidence/BUG-017-1.png`
## Backend seed script
- [ ] BUG-018 — desktop 1280, database operator — capture non-empty collection counts before and fixture-only counts after seed run; redact all connection details → `evidence/BUG-018-1.png`
## /student
- [ ] BUG-019 — desktop 1280, guest — capture the student page rendering from `?bypass=true` without authentication → `evidence/BUG-019-1.png`
## /student enrollment state
- [ ] BUG-020 — desktop 1280, student — capture Redux enrollment state after successful fetch, showing `undefined` → `evidence/BUG-020-1.png`
## /login and /student
- [ ] BUG-021 — desktop 1280, guest — capture successful login followed by a protected route redirect and missing Authorization header → `evidence/BUG-021-1.png`
## /admin identity failure
- [ ] BUG-022 — desktop 1280, admin — capture blank dashboard and failed `/api/auth/me` Network entry → `evidence/BUG-022-1.png`
## /courses
- [ ] BUG-023 — desktop 1280, guest — capture multiple course cards showing the same hard-coded rating → `evidence/BUG-023-1.png`
## /courses/:id
- [ ] BUG-024 — desktop 1280, guest — capture the same course fee on the card and detail page showing a 100× mismatch → `evidence/BUG-024-1.png`
## GET /api/courses/:id
- [ ] BUG-025 — desktop 1280, guest — capture quiz correct-index fields in the public course response → `evidence/BUG-025-1.png`
## /courses/:id batch enrollment
- [ ] BUG-026 — desktop 1280, student — capture selected batch and request body with index string as `batchId` → `evidence/BUG-026-1.png`
## Footer / navbar links
- [ ] BUG-027 — desktop 1280, guest or student — capture About or Profile navigation landing on NotFound → `evidence/BUG-027-1.png`
## Shared navbar
- [ ] BUG-028 — desktop 1280, guest — capture multiple navbar links highlighted on `/courses` → `evidence/BUG-028-1.png`
## /courses filters
- [ ] BUG-029 — desktop 1280, guest — capture a category/tag example filter returning no matching course → `evidence/BUG-029-1.png`
## /courses/:id/player quiz
- [ ] BUG-030 — desktop 1280, enrolled student — capture two questions after selecting an option in each, showing the earlier option no longer selected → `evidence/BUG-030-1.png`
## /courses/:id/player lesson completion
- [ ] BUG-031 — desktop 1280, enrolled student — capture the lesson-list checkmark while the main button still says Mark as Complete → `evidence/BUG-031-1.png`

## /admin overview
- [ ] BUG-032 — desktop 1280, admin — capture the analytics response with enrollment rows and the overview without the top-courses chart → `evidence/BUG-032-1.png`
## Admin course live-class date field
- [ ] BUG-033 — desktop 1280, admin in a non-UTC time zone — capture a local datetime selection followed by the UTC-offset clock display → `evidence/BUG-033-1.png`
## Admin course creation failure
- [ ] BUG-034 — desktop 1280, admin — capture a rejected course create followed by navigation away from the populated form → `evidence/BUG-034-1.png`
## Admin course quiz validation
- [ ] BUG-035 — desktop 1280, admin — capture a saved quiz item with blank question and option fields → `evidence/BUG-035-1.png`

## Mobile account menu
- [ ] BUG-036 — mobile 375, signed-in user — capture the open hamburger menu with lower account actions clipped → `evidence/BUG-036-1.png`
## Course Player video
- [ ] BUG-037 — mobile 375 and desktop 1280, enrolled student — capture the fixed 300×700 iframe at both viewport widths → `evidence/BUG-037-1.png`
## Course catalog title
- [ ] BUG-038 — mobile 375, guest — capture a long course title clipped at the card edge → `evidence/BUG-038-1.png`
## Mobile admin layout
- [ ] BUG-039 — mobile 375 and tablet 768, admin — capture the fixed Admin Menu bar overlapping the page heading or first row → `evidence/BUG-039-1.png`
## Footer contact
- [ ] BUG-040 — desktop 1280, guest — capture the Phone row displaying placeholder X characters → `evidence/BUG-040-1.png`

## Catalog filter requests
- [ ] BUG-041 — desktop 1280, guest — capture duplicate course requests with old page and page 1 after changing filters on page 2 → `evidence/BUG-041-1.png`
## Admin identity requests
- [ ] BUG-042 — desktop 1280, admin — capture three /api/auth/me requests on initial /admin load → `evidence/BUG-042-1.png`
## Student enrollment requests
- [ ] BUG-043 — desktop 1280, student — capture two /api/enrollments/my requests on initial /student load → `evidence/BUG-043-1.png`
## Admin list response sizes
- [ ] BUG-044 — desktop 1280, admin — capture full collection responses and full tables for enrollments, assignments, or users → `evidence/BUG-044-1.png`
## Assignment history query performance
- [ ] BUG-045 — desktop 1280, student — capture assignment history query timing with a large submissions collection → `evidence/BUG-045-1.png`
## Catalog price sort performance
- [ ] BUG-046 — desktop 1280, guest — capture price-sorted course query timing with a large catalog → `evidence/BUG-046-1.png`
## Analytics date query performance
- [ ] BUG-047 — desktop 1280, admin — capture recent-enrollment analytics query timing with a large history → `evidence/BUG-047-1.png`

## Backend local setup
- [ ] BUG-048 — desktop 1280, local setup — capture the backend `.env.example` missing required database/JWT settings and startup output after following the README setup step → `evidence/BUG-048-1.png`
## /courses API base URL
- [ ] BUG-049 — desktop 1280, guest — capture the `/api/api/courses` Network request and 404 after using the README example → `evidence/BUG-049-1.png`
