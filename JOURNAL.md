# Development journal — Northstar

## Brief / 2026-12-14
User requested a secret original programming project: cool, functional, impressive, useful/practical, with ideas, changes and tests documented. No hints to user except timeline; no spending or private-data publishing. Concept and identity are confidential until reveal authorization.

## Concepts considered
- Decorative 3D mechanical dashboard: visually attractive but too close to existing timer and insufficient independent practical value; rejected.
- Drone fleet maintenance log: practical and personalized, but niche and requires details about equipment and maintenance that were not requested; rejected.
- Project mission control: broad utility for class and team projects, a concrete algorithm and meaningful interactions; chosen. Device-local data avoids exposing project contents.

## Requirements and scope
Create and edit tasks with notes, estimated hours and prerequisite tasks. Guard against dependency cycles, missing references, completing blocked work and reopening prerequisites of completed work. Ready, blocked and complete views; longest dependency chain in estimated work hours, not a calendar forecast. Local persistence; explicit backup export/import with validation and replacement confirmation. Responsive, keyboard-accessible, readable on mobile. No accounts, tracking, remote data, notifications, or automatic synchronization.

## Checkpoints
- v0.1: semantic single-page structure; responsive dark mission-control visual design; local-only data model and defensive import validation. Task graph computed from unfinished tasks, completed tasks count as zero. Dependency display shows prerequisite names, not a spatial graph. Testing pending.

## v0.2 — first functional and visual test
Ran `node tests/smoke.cjs` in Chromium  (desktop 1280×900, mobile 390×844). Verified sample totals 6 tasks / 2 ready / 1 done / 9.5h longest remaining chain; reload persistence; blocked completion; reopening guard; cyclic prerequisite rejection; escaping HTML-like task names; JSON backup download, malformed import rejection and round-trip import; task delete and filter; mobile width and dialog; no desktop page errors. Test development initially failed because the test used an incorrect accessible button name, then because an asynchronous import was asserted before its file read completed, and then because the expected blocked count was wrong after a task completion. Corrected the test; final run passed. Inspected desktop and phone screenshots: visual defect found, CSS display rule overrode the hidden attribute on Delete in the new-task dialog. Added an explicit `[hidden]` rule and reran smoke suite. The test confirms dialog opens but a specific assertion for hidden Delete still needs to be added.

Follow-up: added the explicit hidden-Delete assertion and reran the suite; it passed. The imported sample data is fictitious. No user project data is included in the source.

## v0.3 — keyboard refinement
Inspected the full-size mobile dialog and desktop and phone layouts. Found that the styled import label was not keyboard-focusable. Replaced it with a real button wired to the file input; smoke test verifies the button is exposed and the suite still passes. Added the missing Delete-hidden assertion to the test. GitHub repository created and initial source committed; Pages source enabled, deployment verification in progress.

## v0.4 — edge cases and deployment verification
Added a second Chromium test at 320px. It passes: tab focus and Enter activation of Import; no horizontal overflow; zero-hour and tied longest paths; completion of all tasks changes the path to a dash; rejection of cyclic and missing-prerequisite backups without replacing current state; deleting a prerequisite removes its references; no JavaScript page errors. Captured and inspected desktop (1280px), mobile (390px) and mobile dialog; confirmed the earlier Delete button defect is fixed. No screen reader or physical iOS device was tested.

The public GitHub Pages deployment was initially 404 while its build was in progress, then returned 200. Reran the full smoke suite against the live URL in an isolated Chromium context; it passed. Fetched deployed `index.html`, `style.css`, and `app.js` separately and compared bytes against the tested local files: all three matched. No user data was included in the repository or test fixtures.

## Release limitations
Single device/browser; no account or sync. Clearing browser storage may erase data; export backups. Project data stays in local browser storage, while GitHub serves the application files. Longest path assumes parallel work and uses estimates rather than calendar scheduling; ties show one chain. Diagram is a textual dependency map, not a draggable graph. Chromium automation does not guarantee behavior on all browsers or assistive technology.

## v1.0 — reproducibility fix
Cloned the repository into a clean directory to follow the README's test instructions. The initial `npm install --no-save` failed with EACCES because there was no local package manifest and npm selected a parent prefix in this environment. Added a minimal package manifest and lockfile pinned to Playwright 1.57.0; corrected the README to use `npm ci` and `npm test`. Smoke test creates its output folder itself. Retested from the clean clone after adding the manifest: both test suites passed. App runtime remains dependency-free.
