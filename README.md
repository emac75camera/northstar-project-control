# Northstar

A local-first project planning tool: define tasks, prerequisites and estimated effort, and see what is ready and the longest remaining dependency chain.

## Use
Open `index.html` in a modern browser. Add tasks, optionally select prerequisites, and mark tasks done in order. The example demonstrates a small dependency network. The longest path is a sum of estimated effort for one unfinished dependency chain, not a deadline or prediction; independent work is assumed able to proceed in parallel. Ties show one path. Edits are saved in this browser's local storage. Export a JSON backup before clearing browser data, changing devices, or replacing a project; Import validates and replaces the current project only with confirmation. No data is sent to a server by the app.

## Caveats
Storage is device/browser-specific, can be cleared by the browser, and may be unavailable in restricted browsing environments. Export backups regularly. The map is a compact prerequisite listing, not an interactive graph. This is a single-project, single-user tool; it does not sync or schedule people. Maximum 300 imported tasks, 10,000 estimated hours per task, 1 MB backups. Each task can have a zero-hour estimate. Tested results and project decisions are recorded in `JOURNAL.md`.

## Running the smoke test
With Node.js and Google Chrome installed, run `npm install --no-save playwright@1.57.0`, `mkdir -p checks`, then `node test-smoke.cjs` from the project directory. The test uses `/usr/bin/google-chrome`; adjust that path if your installation differs. The app itself does not need Node or any dependencies.

The additional edge suite is `node test-edge.cjs`; it checks keyboard focus, 320px layout, graph edge cases, and invalid backups. To run the smoke suite against an already deployed copy, set `APP_URL` to its URL before running the command.
