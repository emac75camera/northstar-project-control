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
