# BUG-008 — New Course Enrollment Always Fails

| Severity | Priority | Category | Side | Status |
|---|---|---|---|---|
| High | P2 | Functional | Backend | Unresolved |

## 1. Bug ID & Title
BUG-008 — New Course Enrollment Always Fails

## 2. Location & Steps to Reproduce
**Page / feature:** Enrollment API `POST /api/enrollments/:courseId`
**Code:** `backend/src/routes/enrollment.routes.js:5-9` — authenticated route; `backend/src/controllers/enrollment.controller.js:3-13` — handler; `backend/src/services/enrollment.service.js:4-25` — enrollment logic; `backend/src/models/Enrollment.js:17-18` — unique student/course index

Steps:
1. Authenticate as a student who is not enrolled in an existing course.
2. Send `POST /api/enrollments/<courseId>`.
3. Observe the response.

## 3. Expected vs. Actual Result
**Expected:** Create an enrollment and return HTTP 201.
**Actual:** When no enrollment exists, the service throws `Already enrolled in this course` and the controller returns HTTP 400. If the student is already enrolled, the service attempts another create and hits the unique student/course index instead.

## 4. Severity & Evidence
**Severity:** High — students cannot enroll in courses through this endpoint.  **Priority:** P2
**Evidence:** TODO
**Root cause:** The existence check is inverted: the service throws when `findOne` returns no enrollment, then creates only when one already exists.

**Where to look / Screenshot to take:**
- URL: `http://localhost:5000/api/enrollments/<course-id>` — viewport: desktop 1280 (API client or Network panel)
- Logged in as: student
- Capture: enrollment request for a course the student has not joined and the HTTP 400 response
- Also capture: code at `backend/src/services/enrollment.service.js:8-25`
- Save as: `bugs/evidence/BUG-008-1.png`

## 5. Fix & Verification Status
**Fix:** Not fixed yet. No source diff was made.
**Verification:** Code-confirmed, not yet reproduced in UI. A missing enrollment triggers the error branch; an existing enrollment proceeds to create, while the model has a unique student/course index.
**Status:** Unresolved