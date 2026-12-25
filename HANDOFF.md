# Handoff

Where Seaglass Open stands and how to pick it up: for a maintainer or a coding agent starting a new session. Read this,
then [ROADMAP.md](ROADMAP.md), [CONTRIBUTING.md](CONTRIBUTING.md) and [tests/README.md](tests/README.md).

## Where it stands

The latest release is **0.2.5**, from Nov 28, 2026. `main` is one bug fix past it. Each release is a tag on `main`.

| Release | What it added |
|---|---|
| 0.2.0 | Households: everything separate per person (`owner_id` on every personal table), invites, owner and adult roles |
| 0.2.1 | Kid accounts (teach mode, small AI allowance), invite QR codes, AI usage per person with daily and monthly limits |
| 0.2.2 | The Family space (shared pages, tasks, calendar); setup goes on after the account (Claude key or "later" or no AI, models, web, limits, invites); keys saved encrypted in the app; 6-character passwords |
| 0.2.3 | Sharing a page and its sub-pages with one person, to view or edit |
| 0.2.4 | Importing from Notion, Obsidian, Markdown, Apple Notes, Google Keep and Evernote ([docs/IMPORTING.md](docs/IMPORTING.md)) |
| 0.2.5 | Sturdier imports: a failed group of pages is retried in smaller parts, size is measured in bytes, and only an import can set a page's dates |
| after 0.2.5 | The `/`, `@` and `[[` menus no longer open inside links and addresses or over a dialog, and a menu with no results hides itself (`allowHere` in `editor/suggest.tsx`) |

Nobody runs a shared copy: `wrangler.jsonc` names the Worker `seaglass` and has no database or KV ids. Each person
deploys their own copy ([docs/SETUP.md](docs/SETUP.md)).

## Not verified yet

- **Importers** were tested only with exports built to match each app's format (`tests/browser/import-fixtures.py`), never
  with a real export. The most useful check is a real Notion export (Markdown & CSV) imported into a deployed copy.
- **The menu fix** was checked in a phone-sized browser, not on a real iPhone.
- **Limits only a real deploy has** (local dev enforces none of them):
  - 50 database calls per request on the free plan.
  - The CPU time per request.
  - 2 MB per D1 row.

  The importer is built around them: `notes.ts` `createMany` makes all of a request's pages in one batch, requests are
  capped at 25 pages and 1.5 MB, and pages at 600 KB. A run on a real free-plan Worker hasn't been done.

## Map of the code (what 0.2 added)

- **Scopes** (`src/worker/scope.ts`). `scoped(db, owner)` fills `{owner}` in every query on a personal table, and
  `system(db)` needs `/*any-owner*/` to look across people. Every table is in either `PERSONAL` or `SYSTEM_TABLES`, and
  `npm run check:scope` fails on any table in neither. More in [docs/HOUSEHOLDS.md](docs/HOUSEHOLDS.md).
- **Spaces** (`src/shared/space.ts`, rewritten in `index.ts` `fetch()`):
  - **Family:** `/api/s/family/...` runs as owner `family`, only for the routes `familyAllows` lists.
  - **A shared page:** `/api/s/share/<id>/...` goes through `sharing.ts` `gate`. It checks the level, keeps the request
    to the shared branch, and runs it in the page owner's scope.
  - **The app side:** `space.ts` wraps `fetch` and reads `?space=family` or `?share=<id>` from the page address.
- **AI settings and limits:**
  - `aisettings.ts`: the household's mode (on, later or off), allowed models and web search.
  - `usage.ts`: the usage ledger and per-person rules, checked before every model call.
  - `keys.ts`: keys saved in the app, sealed; a Worker secret wins.
- **People:** `household.ts` handles invites, joining, roles, removing someone, and an owner setting a new password.
  Sharing a page is `sharing.ts`.
- **Importing:**
  - In the browser, `src/client/import/`:
    - `zip.ts`: the zip reader.
    - `md5.ts`: Evernote finds pictures by their MD5.
    - `convert.ts`: Markdown, HTML and plain text into page HTML.
    - `sources.ts`: reads each app's export.
    - `run.ts`: uploads files and fills in links.
    - `send.ts`: sends pages in batches and splits a failed batch.
  - On the Worker: `src/worker/importer.ts` and `notes.ts` `createMany`.

## Testing

Run suites against a **second dev server with its own data**, never the one holding real notes:

```powershell
$env:SEAGLASS_STATE = "$env:TEMP\seaglass-test-1"   # a new folder each time is the easiest way to start empty
npx wrangler d1 migrations apply seaglass --local --persist-to $env:SEAGLASS_STATE
npx vite --port 5174 --strictPort
$env:SEAGLASS_URL = "http://localhost:5174"
```

- **`.dev.vars` in test mode:** `ANTHROPIC_API_KEY=mock`, `AUTH_OPEN=1`, `DEFAULT_AGENT_PERMISSIONS=free`.
- **Empty database:** the household suites (`households`, `invites`, `usage`, `family`, `setup`, `sharing`) need one with
  no accounts. Wipe every table between suites, or start a new state folder.
- **`SEAGLASS_STATE`** must be set for `households` and `invites`, because they change accounts through SQL.
- **On Windows**, set `PYTHONIOENCODING=utf-8`, or a suite that prints an emoji crashes.
- **Expected failures:** with `AUTH_OPEN=1`, 7 checks fail by design (4 in `mcp`, 3 in `capture`), because they need
  sign-in turned on. Everything else should pass.
- **Browser tests** need Playwright (`npm i --no-save playwright` and `npx playwright install chromium`). Check any screen
  you change at 390px too.
- **Upgrades:** `node tests/upgrade/run.mjs <last tag>` runs the previous release on a fresh database, upgrades it to this
  checkout and checks the old data. It uses port 5175.

## Releasing

1. Work on a branch.
2. Run `npm run typecheck`, `npm run build`, `npm run check:scope`, every API suite, the browser suites the change touches,
   the unit tests, and the upgrade test from the last tag.
3. Bump `version` in `package.json`, and update `ROADMAP.md`, `README.md`, `tests/README.md` and any doc in `docs/` the
   change affects.
4. Before pushing, search the diff for personal names, ids and keys: this repo is public.
5. Merge into `main` with `--no-ff`, tag `vX.Y.Z`, and push `main`, the branch and the tag.
6. Never move or re-push a tag that's already out. Fix forward with the next patch release.

A release that adds a migration must say so in its notes. People apply it themselves (docs/SETUP.md, Updating).

## Things learned the hard way

- **Dialogs** opened from the sidebar must render through a portal to `document.body`. Inside the phone drawer they slid
  away with it.
- **`aisettings.ts`** builds its defaults lazily (`defaults()`). Reading `MODELS` at module top level was a circular
  import that crashed a fresh server.
- **Upserts** on personal tables need `WHERE table.owner_id = excluded.owner_id`, or one person's insert could update
  another's row.
- **Imports** can never reuse another person's page id (`importAll` gives such ids new ones; `createMany` refuses them).
- **Free plan limit:** a `db.batch()` counts as one database call against the 50, so bulk writes belong in one batch.
- **D1 size limits are in bytes:** 2 MB per row, 100 KB per SQL statement. Sealing makes a value about 4/3 bigger, and a
  page's history entry holds a second copy.
- **Suggestion menus** open after their character anywhere in a word, as Notion's do. That's why `allowHere` refuses
  links, web and email addresses, and paths.

## What's next

From [ROADMAP.md](ROADMAP.md), with what each one needs:

- **0.3, other AI providers** (OpenAI, Google, OpenRouter, Ollama and compatible addresses), with an adapter per provider
  and a table of what each model can do. Needs test keys for each provider before the code can be checked.
- **0.4, updates from inside the app.** Needs a decision first: it means storing a deploy credential in the Worker. The
  same release adds the boot screen saying what's happening and Stable and Beta channels.
- **Smaller pieces:**
  - A comment-only share level. Comments first need to record who wrote them.
  - Reminders for Family tasks.
  - A printable recovery kit for the owner.
  - A "try it first" demo household.
  - Starter sets (student, family, writer).
  - Export as Markdown and HTML.
