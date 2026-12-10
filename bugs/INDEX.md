# Bug Index — CourseMaster

Total: 49  |  Critical 1 · High 7 · Medium 28 · Low 13  |  Fixed & Verified 0 / 49

| ID | Title | Severity | Priority | Category | Side | Location | Status |
|---|---|---|---|---|---|---|---|
| [BUG-018](reports/BUG-018-seed-script-deletes-existing-data.md) | Seed Script Deletes Existing Data | Critical | P1 | Backend/DB | Backend | `backend/seed.js:17-22` | Unresolved |
| [BUG-002](reports/BUG-002-bcrypt-passwords-cannot-log-in.md) | Bcrypt Passwords Cannot Log In | High | P2 | Auth | Backend | `backend/src/services/auth.service.js:39-41` | Unresolved |
| [BUG-008](reports/BUG-008-new-course-enrollment-always-fails.md) | New Course Enrollment Always Fails | High | P2 | Functional | Backend | `backend/src/services/enrollment.service.js:8-17` | Unresolved |
| [BUG-009](reports/BUG-009-students-can-change-others-progress.md) | Students Can Change Others' Progress | High | P2 | Auth | Backend | `backend/src/services/enrollment.service.js:36-62` | Unresolved |
| [BUG-013](reports/BUG-013-quiz-score-is-ten-times-too-low.md) | Quiz Score Is Ten Times Too Low | High | P2 | Data | Backend | `backend/src/services/quiz.service.js:32-35` | Unresolved |
| [BUG-016](reports/BUG-016-ban-and-role-changes-leave-tokens-active.md) | Ban and Role Changes Leave Tokens Active | High | P2 | Auth | Backend | `backend/src/middlewares/authMiddleware.js:13-16` | Unresolved |
| [BUG-021](reports/BUG-021-login-stores-token-under-wrong-key.md) | Login Stores Token Under Wrong Key | High | P2 | Auth | Frontend | `frontend/src/utils/auth.js:1-3` | Unresolved |
| [BUG-025](reports/BUG-025-public-course-api-exposes-quiz-answers.md) | Public Course API Exposes Quiz Answers | High | P2 | Data | Both | `backend/src/services/course.service.js:61-65` | Unresolved |
| [BUG-001](reports/BUG-001-admin-key-cannot-assign-admin-role.md) | Admin Key Cannot Assign Admin Role | Medium | P3 | Auth | Backend | `backend/src/services/auth.service.js:8-20` | Unresolved |
| [BUG-003](reports/BUG-003-invalid-jwt-gets-404-from-me.md) | Invalid JWT Gets 404 From /me | Medium | P3 | Auth | Backend | `backend/src/middlewares/authMiddleware.js:17-19` | Unresolved |
| [BUG-004](reports/BUG-004-course-update-clears-required-title.md) | Course Update Clears Required Title | Medium | P3 | Validation | Backend | `backend/src/services/admin.service.js:13-16` | Unresolved |
| [BUG-005](reports/BUG-005-assignment-course-filter-is-ignored.md) | Assignment Course Filter Is Ignored | Medium | P3 | Data | Backend | `backend/src/controllers/admin.controller.js:43-46` | Unresolved |
| [BUG-006](reports/BUG-006-review-accepts-invalid-status.md) | Review Accepts Invalid Status | Medium | P3 | Validation | Backend | `backend/src/services/admin.service.js:76-90` | Unresolved |
| [BUG-007](reports/BUG-007-analytics-window-includes-31-days.md) | Analytics Window Includes 31 Days | Medium | P3 | Data | Backend | `backend/src/services/admin.service.js:98-100` | Unresolved |
| [BUG-010](reports/BUG-010-arbitrary-lesson-ids-inflate-progress.md) | Arbitrary Lesson IDs Inflate Progress | Medium | P3 | Data | Backend | `backend/src/services/enrollment.service.js:45-58` | Unresolved |
| [BUG-011](reports/BUG-011-progress-save-is-not-awaited.md) | Progress Save Is Not Awaited | Medium | P3 | Backend/DB | Backend | `backend/src/services/enrollment.service.js:60-62` | Unresolved |
| [BUG-012](reports/BUG-012-search-fails-on-regex-characters.md) | Search Fails on Regex Characters | Medium | P3 | Data | Backend | `backend/src/services/course.service.js:21-25` | Unresolved |
| [BUG-014](reports/BUG-014-assignment-accepts-unknown-lessons.md) | Assignment Accepts Unknown Lessons | Medium | P3 | Validation | Backend | `backend/src/services/assignment.service.js:4-17` | Unresolved |
| [BUG-015](reports/BUG-015-uppercase-ids-bypass-self-action-guards.md) | Uppercase IDs Bypass Self-Action Guards | Medium | P3 | Auth | Backend | `backend/src/controllers/user.controller.js:12-19` | Unresolved |
| [BUG-017](reports/BUG-017-database-errors-leak-in-production.md) | Database Errors Leak in Production | Medium | P3 | Backend/DB | Backend | `backend/app.js:38-46` | Unresolved |
| [BUG-019](reports/BUG-019-protected-route-fails-open.md) | Protected Route Fails Open | Medium | P3 | Auth | Frontend | `frontend/src/routes/ProtectedRoute.jsx:10-29` | Unresolved |
| [BUG-020](reports/BUG-020-enrollment-fetch-stores-undefined-state.md) | Enrollment Fetch Stores Undefined State | Medium | P3 | Data | Frontend | `frontend/src/store/slices/enrollmentSlice.js:82-86` | Unresolved |
| [BUG-022](reports/BUG-022-admin-dashboard-goes-blank-on-identity-error.md) | Admin Dashboard Goes Blank on Identity Error | Medium | P3 | Functional | Frontend | `frontend/src/pages/admin/components/AdminDashboard.jsx:15-24` | Unresolved |
| [BUG-024](reports/BUG-024-course-detail-price-is-100-times-higher.md) | Course Detail Price Is 100 Times Higher | Medium | P3 | Data | Frontend | `frontend/src/pages/CousrseDetails/CourseDetails.jsx:110-116` | Unresolved |
| [BUG-026](reports/BUG-026-batch-selection-sends-index-as-id.md) | Batch Selection Sends an Index as ID | Medium | P3 | API | Both | `frontend/src/pages/CousrseDetails/CourseDetails.jsx:56-58` | Unresolved |
| [BUG-029](reports/BUG-029-catalog-filters-reject-example-values.md) | Catalog Filters Reject Example Values | Medium | P3 | Data | Both | `backend/src/services/course.service.js:28-36` | Unresolved |
| [BUG-030](reports/BUG-030-quiz-questions-share-one-radio-group.md) | Quiz Questions Share One Radio Group | Medium | P3 | Functional | Frontend | `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:769-778` | Unresolved |
| [BUG-035](reports/BUG-035-course-forms-allow-empty-quiz-questions.md) | Course Forms Allow Empty Quiz Questions | Medium | P3 | Validation | Both | `frontend/src/pages/admin/pages/CreateCourse.jsx:567-603` | Unresolved |
| [BUG-036](reports/BUG-036-mobile-navbar-menu-clips-account-actions.md) | Mobile Navbar Menu Clips Account Actions | Medium | P3 | UI/UX | Frontend | `frontend/src/components/shared/Navbar.jsx:137-143` | Unresolved |
| [BUG-037](reports/BUG-037-course-player-video-uses-fixed-portrait-dimensions.md) | Course Player Video Uses Fixed Portrait Dimensions | Medium | P3 | UI/UX | Frontend | `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:143-150` | Unresolved |
| [BUG-039](reports/BUG-039-mobile-admin-menu-overlaps-page-content.md) | Mobile Admin Menu Overlaps Page Content | Medium | P3 | UI/UX | Frontend | `frontend/src/pages/admin/components/AdminSidebar.jsx:57-65` | Unresolved |
| [BUG-044](reports/BUG-044-admin-list-endpoints-return-entire-collections.md) | Admin List Endpoints Return Entire Collections | Medium | P3 | Performance | Backend | `backend/src/services/admin.service.js:26-48` | Unresolved |
| [BUG-045](reports/BUG-045-assignment-history-queries-have-no-supporting-index.md) | Assignment History Queries Have No Supporting Index | Medium | P3 | Backend/DB | Backend | `backend/src/services/assignment.service.js:22-39` | Unresolved |
| [BUG-046](reports/BUG-046-course-price-sorting-has-no-supporting-index.md) | Course Price Sorting Has No Supporting Index | Medium | P3 | Performance | Backend | `backend/src/services/course.service.js:39-49` | Unresolved |
| [BUG-047](reports/BUG-047-analytics-date-query-has-no-created-at-index.md) | Analytics Date Query Has No CreatedAt Index | Medium | P3 | Backend/DB | Backend | `backend/src/services/admin.service.js:98-104` | Unresolved |
| [BUG-048](reports/BUG-048-backend-env-example-omits-required-vars.md) | Backend Env Example Omits Required Vars | Medium | P3 | Docs/Config | Backend | `backend/.env.example:1-8` | Unresolved |
| [BUG-023](reports/BUG-023-every-course-shows-4-9-rating.md) | Every Course Shows a 4.9 Rating | Low | P4 | Data | Frontend | `frontend/src/components/CourseCard/CourseCard.jsx:21-23` | Unresolved |
| [BUG-027](reports/BUG-027-visible-links-open-not-found.md) | Visible Links Open Not Found | Low | P4 | Functional | Frontend | `frontend/src/components/shared/Footer.jsx:29-32` | Unresolved |
| [BUG-028](reports/BUG-028-all-navbar-links-look-active.md) | All Navbar Links Look Active | Low | P4 | UI/UX | Frontend | `frontend/src/components/shared/Navbar.jsx:13-16` | Unresolved |
| [BUG-031](reports/BUG-031-completed-lesson-button-never-shows-completed-state.md) | Completed Lesson Button Never Shows Completed State | Low | P4 | Functional | Frontend | `frontend/src/pages/CoursePlayer/CoursePlayer.jsx:153-159` | Unresolved |
| [BUG-032](reports/BUG-032-overview-omits-top-courses-chart.md) | Overview Omits the Top Courses Chart | Low | P4 | Data | Frontend | `frontend/src/pages/admin/pages/AdminOverview.jsx:135-139` | Unresolved |
| [BUG-033](reports/BUG-033-live-class-time-displays-in-utc-clock-time.md) | Live Class Time Displays in UTC Clock Time | Low | P4 | UI/UX | Frontend | `frontend/src/pages/admin/pages/CreateCourse.jsx:411,419` | Unresolved |
| [BUG-034](reports/BUG-034-failed-course-creation-redirects-away-from-form.md) | Failed Course Creation Redirects Away From the Form | Low | P4 | Functional | Frontend | `frontend/src/pages/admin/pages/CreateCourse.jsx:68-71` | Unresolved |
| [BUG-038](reports/BUG-038-long-course-titles-are-clipped-in-catalog-cards.md) | Long Course Titles Are Clipped in Catalog Cards | Low | P4 | UI/UX | Frontend | `frontend/src/components/CourseCard/CourseCard.jsx:8,35-37` | Unresolved |
| [BUG-040](reports/BUG-040-footer-displays-placeholder-phone-number.md) | Footer Displays a Placeholder Phone Number | Low | P4 | UI/UX | Frontend | `frontend/src/components/shared/Footer.jsx:47-50` | Unresolved |
| [BUG-041](reports/BUG-041-catalog-filters-send-duplicate-requests.md) | Catalog Filters Send Duplicate Requests After Pagination | Low | P4 | Performance | Frontend | `frontend/src/components/CourseCard/CoursesSection.jsx:48-62` | Unresolved |
| [BUG-042](reports/BUG-042-admin-route-fetches-identity-multiple-times.md) | Admin Route Fetches Identity Multiple Times | Low | P4 | Performance | Frontend | `frontend/src/components/shared/Navbar.jsx:25-37` | Unresolved |
| [BUG-043](reports/BUG-043-student-dashboard-fetches-enrollments-twice.md) | Student Dashboard Fetches Enrollments Twice | Low | P4 | Performance | Frontend | `frontend/src/layouts/MainLayout.jsx:19-22` | Unresolved |
| [BUG-049](reports/BUG-049-readme-base-urls-duplicate-api-prefix.md) | README Base URLs Duplicate API Prefix | Low | P4 | Docs/Config | Both | `backend/README.md:101; frontend/README.md:59` | Unresolved |
