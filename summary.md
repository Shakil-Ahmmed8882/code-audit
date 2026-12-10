# Summary — What To Do

**Goal:** Find and fix **20+ bugs** in the CourseMaster project (JavaScript, MERN-style: Next/React frontend + Node/Express/MongoDB backend with three-layer architecture), document each bug, and submit fixed repos + a bug report doc. No UI submission.

## Resources
- Live app: https://course-master-front-end.vercel.app/
- Frontend: https://github.com/Pullock4981/courseMaster_frontEnd
- Backend: https://github.com/Pullock4981/courseMaster_Backend

## Deliverables (what gets submitted)
1. Frontend repo — **my own fork/copy**, with fixes pushed (do NOT modify the originals)
2. Backend repo — **my own fork/copy**, with fixes pushed
3. Bug report as a **Google Doc** (Drive links for evidence)

Deadline: not announced yet (Roni to confirm). Expect more than one day of work.

## Plan
1. **Setup** — clone/fork both repos into this folder, `npm install`, create `.env` from `.env.example` (MongoDB connection required), use demo credentials from the README, run both and confirm front ↔ back communicate.
2. **Explore live app** — learn expected behaviour first.
3. **Bug bash** — check every area:
   - UI/UX: broken layout, inconsistency, overlap, responsiveness, **spelling mistakes (count as bugs)**
   - Functional: buttons, forms, links, navigation
   - Auth: login, registration, protected routes, role-based access (verify login page + all post-login routes)
   - API: failed requests, wrong responses, loading/error states
   - Validation: missing/invalid input (e.g. 10 saved as 1000)
   - Data handling: wrong display, missing records, unexpected state
   - Backend/DB: wrong business logic, API errors (bugs definitely exist here)
   - Performance: repeated requests, crashes, slow APIs (2s → 7s is a bug)
   - Only report what I can reproduce or substantiate.
4. **Fix** — clean code, keep existing architecture, handle loading/validation/error/success states, verify each fix, check for regressions.
5. **Document** each bug, then push fixed code to my own GitHub repos.

## Bug report format (per bug)
1. **Bug ID & Title** — `BUG-001`, `BUG-002`, … (sequential)
2. **Location & Steps to Reproduce**
3. **Expected vs Actual**
4. **Severity & Evidence** — Critical / High / Medium / Low + screenshot/recording Drive link (evidence is NOT in the template; add it)
5. **Fix & Verification Status** — what changed (code snippet OK) + `Fixed & Verified` / `Unresolved`

Also give each bug a **Priority** (P1–P4). Sort the doc **Critical first → Low last**.

| Severity | Meaning |
|---|---|
| Critical | Major feature unusable, crash, severe security issue |
| High | Important feature fails / significantly wrong behaviour |
| Medium | Wrong behaviour but a workaround exists |
| Low | Minor UI issue / low-impact inconsistency |

| Priority | Meaning |
|---|---|
| P1 | Fix immediately |
| P2 | ASAP |
| P3 | After higher priorities |
| P4 | Low urgency |

## Folder layout (planned)
```
E:\code-audit\
├── assignment.md        # full original assignment text
├── summary.md           # this file
├── frontend/   # (to clone)
└── backend/    # (to clone)
```

## Working tips
- Keep a running `bugs.md` log while exploring (ID, location, steps, expected/actual, severity) and take screenshots as I go — easier than reconstructing later.
- Commit one bug fix per commit, with the BUG-ID in the message, so the report maps cleanly to the code.
- Push to my own GitHub repos, never the originals.
