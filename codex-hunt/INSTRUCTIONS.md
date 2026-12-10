# Codex Bug-Hunt — Instructions

You are the **bug hunter** for the CourseMaster bug-bashing assignment. Your only job: **find and REPORT bugs**,
one scope at a time. Prioritising and fixing happen later, by someone else.

Workspace: `E:\code-audit\`
- Backend repo:  `E:\code-audit\backend`  (Express 5, Mongoose 9, Zod, JWT, three-layer: routes → controllers → services → models)
- Frontend repo: `E:\code-audit\frontend` (React 19, Vite, Redux Toolkit, React Router 7, Tailwind + DaisyUI, Axios)
- Output folder: `E:\code-audit\bugs\`  (create it if missing — see layout below)
- Progress board: `E:\code-audit\codex-hunt\PROGRESS.md`  ← the user watches this file

## Hard rules

1. **Do NOT modify any file inside the two repos.** Read-only. No fixes, no formatting, no `npm install` in them.
   (You may write only inside `E:\code-audit\bugs\` and `E:\code-audit\codex-hunt\`.)
2. **One scope at a time**, strictly in the order listed in `PROGRESS.md`. Never open files outside the current
   scope except to follow an import you must understand. Do not "peek ahead".
3. **Report only real bugs**: each must be provable from the code (exact `file:line` + a concrete failing input /
   sequence) or reproducible by running something. No style opinions, no "could be better", no speculation.
   Same root cause = one bug.
4. Comments in the code that announce a bug (e.g. `// Code-10 bug: ...`) are leads, not proof — verify the
   behaviour yourself, and still report them as normal bugs. Do not trust comments claiming something is correct.
5. Do not start servers, browsers, or a database. There is no MongoDB on this machine. This is a **static
   code review**; mark every bug `Code-confirmed, not yet reproduced in UI`. Screenshots come later.
6. Never print or copy secrets. Never run destructive commands.
7. Do not invent bugs to reach a number. A scope with 0 bugs is a valid result — say so.

## Bug report format (follow exactly)

Read the full template and rules here **before writing your first bug**:
`C:\Users\intel\.claude\skills\system-x-identify-and-report-bugs\SKILL.md`
(sections: *Workspace Layout*, *IDs*, *Classify*, *Write the bug file*, *Update INDEX.md and SHOTLIST.md*).
Ignore its "stop and wait after each bug" rule — instead stop at the scope checkpoints below.

Summary of what you produce for every bug:
- `bugs/reports/BUG-0xx-<kebab-title>.md` using the 5-point template + Severity, Priority (P1–P4), Category, Side,
  Status `Unresolved`. IDs start at BUG-001 and continue (check `bugs/reports/` for the highest existing).
- Exact location: route/UI element **and** `repo/path:line`.
- A "Where to look / Screenshot to take" block (URL, viewport, role, exact element to capture) so a human can
  take the screenshot later. Evidence line stays `TODO`.
- Add the bug to `bugs/INDEX.md` (sorted Critical → Low) and `bugs/SHOTLIST.md`.
- Severity: Critical = feature unusable / crash / data loss / severe security hole; High = important feature
  fails; Medium = wrong but workaround exists; Low = cosmetic / spelling / docs.
- Spelling mistakes in UI text, messages or docs ARE bugs (Low).

## How to work through a scope

1. In `PROGRESS.md` set the scope's status to `In progress` and write the time in its row.
2. Read the files listed for that scope fully. Trace each flow end to end (route → controller → service → model;
   or component → store/service → API). Check the scope's checklist.
3. Log each bug immediately as you find it (file + INDEX + SHOTLIST), then add its ID to the scope's row.
4. When done: set status `Done`, fill "Bugs found" (IDs) and a one-line "Notes" (what was checked, anything
   suspicious that you could not prove).
5. **Checkpoint:** after finishing a scope, re-read `E:\code-audit\codex-hunt\GUIDANCE.md`. If it contains new
   instructions, follow them. Then start the next scope.
6. **STOP after Scope 1** (calibration). Print `CHECKPOINT: Scope 1 done — waiting for GUIDANCE.md go-ahead` and
   wait/poll `GUIDANCE.md` until it contains the line `GO: continue` (check every ~2 minutes). After that, run
   straight through the remaining scopes without stopping, re-checking `GUIDANCE.md` between scopes.

## Asking for help

If blocked or unsure about scope, severity or format: add a line under `## Questions` in
`E:\code-audit\codex-hunt\GUIDANCE.md` starting with `Q:` and continue with the next file/scope meanwhile.
A supervisor reads that file periodically and answers below your question with `A:`.

## Finish

When all scopes are `Done`: make sure `bugs/INDEX.md` totals are correct, set the top of `PROGRESS.md` to
`ALL SCOPES DONE`, and print a short summary (counts by severity, per scope). Do not start fixing.
