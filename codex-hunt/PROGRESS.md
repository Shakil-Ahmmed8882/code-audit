# Codex Bug-Hunt — Progress Board

**Overall status:** ALL SCOPES DONE   ·   Bugs logged so far: 49   ·   Last update: 2026-12-10 11:16 +06:00

Status values: `Todo` · `In progress` · `Done` · `Blocked`
Order = priority. Work top to bottom. Continue through Scope 12 per supervisor guidance.

| # | Scope | Status | Started | Finished | Bugs found | Notes |
|---|---|---|---|---|---|---|
| 1 | **Backend – Auth & Authorization** | Done | 2026-12-10 09:44 +06:00 | 2026-12-10 09:50 +06:00 | BUG-001, BUG-002, BUG-003 | Traced registration, login, `/me`, JWT middleware, validation, and user model; role-payload escalation is blocked by schema stripping, while `adminKey` is unused. |
| 2 | **Backend – Admin** | Done | 2026-12-10 09:55 +06:00 | 2026-12-10 10:03 +06:00 | BUG-004, BUG-005, BUG-006, BUG-007 | Reviewed all admin routes and handlers plus imported Course, Enrollment, and AssignmentSubmission schemas; confirmed protection checks on every route. |
| 3 | **Backend – Courses & Enrollments** | Done | 2026-12-10 10:04 +06:00 | 2026-12-10 10:09 +06:00 | BUG-008, BUG-009, BUG-010, BUG-011, BUG-012 | Traced course list/detail and enrollment flows through controllers, services, and imported schemas; course-by-id DB setup depends on Scope 5 bootstrap and was not asserted. |
| 4 | **Backend – Assignments & Quizzes** | Done | 2026-12-10 10:07 +06:00 | 2026-12-10 10:12 +06:00 | BUG-013, BUG-014 | Reviewed both submission flows, stats, and schema paths; quiz score scale is wrong and assignments accept lesson IDs absent from the course syllabus. |
| 5 | **Backend – Models, DB config, bootstrap, users, email** | Done | 2026-12-10 10:12 +06:00 | 2026-12-10 10:20 +06:00 | BUG-015, BUG-016, BUG-017, BUG-018 | Reviewed bootstrap/connection errors, users, email, all model schemas, and seed flow; no repo files changed or seed script run. |
| 6 | **Frontend – Auth flow, routes, store, API services** | Done | 2026-12-10 10:18 +06:00 | 2026-12-10 10:29 +06:00 | BUG-019, BUG-020, BUG-021, BUG-022 | Traced auth routes, storage, request headers, Redux state, and admin identity guard; API base matches backend prefix. |
| 7 | **Frontend – Public pages (Home, course list/cards, course details)** | Done | 2026-12-10 10:30 +06:00 | 2026-12-10 10:42 +06:00 | BUG-023, BUG-024, BUG-025, BUG-026, BUG-027, BUG-028, BUG-029 | Lowercase/partial category and tag examples do not match the API's case-sensitive exact filters. |
| 8 | **Frontend – Student dashboard & course player** | Done | 2026-12-10 10:42 +06:00 | 2026-12-10 10:47 +06:00 | BUG-030, BUG-031 | Dashboard stats and student quiz submissions are loaded through the existing APIs; the player has a shared quiz radio name and mismatched completion check. |
| 9 | **Frontend – Admin dashboard pages** | Done | 2026-12-10 10:47 +06:00 | 2026-12-10 10:53 +06:00 | BUG-032, BUG-033, BUG-034, BUG-035 | Reviewed overview, analytics, assignment review, enrollment and user management, course create/edit, and video classes; confirmed several frontend response/validation issues. |
| 10 | **Frontend – UI/UX sweep (layout, responsiveness, consistency, spelling)** | Done | 2026-12-10 10:53 +06:00 | 2026-12-10 10:58 +06:00 | BUG-036, BUG-037, BUG-038, BUG-039, BUG-040 | Static sweep confirmed clipped mobile navigation, fixed video dimensions, clipped long course titles, mobile admin overlap, and placeholder footer contact text. |
| 11 | **Cross-cutting – Performance & stability** | Done | 2026-12-10 10:58 +06:00 | 2026-12-10 11:05 +06:00 | BUG-041, BUG-042, BUG-043, BUG-044, BUG-045, BUG-046, BUG-047 | Found duplicate requests on catalog filters, repeated identity/enrollment fetches, unbounded admin lists, and unindexed assignment, price-sort, and analytics queries. |
| 12 | **Docs & config** | Done | 2026-12-10 11:05 +06:00 | 2026-12-10 11:16 +06:00 | BUG-048, BUG-049 | Checked READMEs, environment examples, scripts, Vercel rewrites, and ignore rules; confirmed a backend env-sample mismatch and duplicate `/api` documentation. |

---

## Scope details (files + checklist)

### 1. Backend – Auth & Authorization
Files: `backend/src/routes/auth.routes.js`, `src/controllers/auth.controller.js`, `src/services/auth.service.js`,
`src/middlewares/authMiddleware.js`, `adminMiddleware.js`, `validate.js`, `src/validators/auth.validation.js`,
`src/utils/generateToken.js`, `src/models/User.js`, `hash.js`
Check: register/login logic, password hashing & compare, duplicate email, role assignment & admin key, JWT creation/verify/expiry,
what is returned (password hash leaked?), `/me`, middleware order, role checks (student vs admin), validation schemas, error status codes.

### 2. Backend – Admin
Files: `src/routes/admin.routes.js`, `src/controllers/admin.controller.js`, `src/services/admin.service.js`
Check: every route protected + admin-only? course CRUD, batches, enrollments listing/filters, assignment review/grading, analytics numbers,
wrong status codes, missing await, wrong HTTP method, unvalidated input.

### 3. Backend – Courses & Enrollments
Files: `src/routes/course.routes.js`, `enrollment.routes.js`, controllers + services of both, `src/models/Course.js`, `Enrollment.js`
Check: pagination/search/sort/filter/tags correctness, price handling, course by id, enroll rules (duplicate enroll, batch), progress %,
complete-lesson logic, "my enrollments" ownership.

### 4. Backend – Assignments & Quizzes
Files: `src/routes/assignment.routes.js`, `quiz.routes.js`, controllers + services of both, `AssignmentSubmission.js`, `QuizSubmission.js`
Check: submit rules, ownership, scoring correctness, stats endpoints, grading, duplicate submissions, validation of answers.

### 5. Backend – Models, DB config, bootstrap, users, email
Files: `app.js`, `server.js`, `api/index.js`, `src/config/db.js`, `src/middlewares/errorMiddleware.js`, `user.routes/controller/service`,
`email.service.js`, all models (schema types, required, enums, indexes, defaults), `seed.js`
Check: CORS config, body parsing, DB connection handling, error middleware output (stack leaks?), unprotected user routes, schema mistakes.

### 6. Frontend – Auth flow, routes, store, API services
Files: `frontend/src/routes/*`, `src/store/*`, `src/services/*`, `src/main.jsx`/router file, Login & Register pages, `src/utils/*`
Check: token storage/attach, login/logout/register handlers, protected + role routes, redirect after login, axios base URL & interceptors,
redux slices (state not updated, wrong selectors), error/loading handling.

### 7. Frontend – Public pages
Files: `src/pages/Home/*`, `src/components/CourseCard/*`, `src/pages/CousrseDetails/*`, `src/components/shared/*`
Check: course list rendering, search/sort/filter/pagination wiring, price/discount display, enroll button behaviour, navbar/footer links.

### 8. Frontend – Student dashboard & course player
Files: `src/pages/student/*`, `src/pages/CoursePlayer/*`
Check: enrolled courses, progress display, mark-complete, assignment submit form, quiz taking & score, video embed.

### 9. Frontend – Admin dashboard pages
Files: `src/pages/admin/*`
Check: course create/edit/delete forms, syllabus/batch editor, enrollments table + filters, assignment review/grading, analytics charts, validation.

### 10. Frontend – UI/UX sweep
Whole `frontend/src`: spelling mistakes in visible text, inconsistent labels/styles, missing responsive classes
(375/768/1280), overlapping/hidden elements, missing empty/loading/error states, dead links/buttons, wrong alt text.

### 11. Cross-cutting – Performance & stability
Both repos: repeated/duplicate requests, effects with missing/wrong deps (loops), N+1 queries, unbounded queries without pagination/limit,
missing indexes on queried fields, heavy work in render, unhandled promise rejections, crashes on null data.

### 12. Docs & config
README(s), `.env.example` (backend one is known to be a copy of the frontend one), `package.json` scripts, `vercel.json`, base-URL
mismatches (`/api` vs `/api/api`), `.gitignore`.
