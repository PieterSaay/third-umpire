# Third Umpire (repo: IA-tool-builder)

Cricket rules assistant. Pick a ruleset, ask a question or describe a scenario, and get an answer with the Law it comes from. Works offline.

## Stack
- Server: Node, Express 4, plain JavaScript (`server/`). Content is JSON in `server/data`.
- Full app: plain HTML, CSS and JavaScript with a service worker (`public/`)
- Static demo for GitHub Pages: `web/`
- Code used by both server and browser: `shared/`

## Commands
- `npm install`: once per clone
- `npm start`: app on http://localhost:3000
- `npm test`: Node's built-in test runner

## Rules
- Matching and answer logic lives only in `shared/`. The server, service worker and static demo all use it, so never copy it.
- Content is original paraphrase that cites the Law or clause number. Never paste official wording. Read "Content policy" in the README before adding data.
- A playing condition must never appear in a ruleset it isn't meant for. The tests check this.
- Before testing `POST /api/content` by hand, point `THIRD_UMPIRE_DATA_DIR` at a copy of the data. Otherwise it changes the committed JSON files.

## Deployment
A push to `claude/ai-subscription-product-design-6ad9r5` publishes the static demo to GitHub Pages. There is no `main` branch.

## Gotchas
- `POST /api/content` and `/admin.html` have no login. Use them for demos only.
- There is no LLM: answers come from keyword matching.

## Current focus
Not set.
