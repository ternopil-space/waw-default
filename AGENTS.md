# Agent Notes

This repository is a WAW backend project. Read this before making changes.

## Project Shape

- Runtime entrypoint is the `waw` CLI, provided by the `@wawjs/cli` package, run from the repository root.
- Local WAW modules live under `server/<moduleName>`; today only `user`, which every project changes.
- Root JSON files such as `config.json` and `server.json` provide runtime config.
- `config.json` maps global modules in `config.modules` as `{ "<name>": "<exact version>" }`:
  `"sem": "26.0.2"` installs `@wawjs/waw-sem@26.0.2` from npm. This template uses core, sem,
  cloudflare, form, translate and telegram from `WebArtWork/waw-packages`. Exact versions only, never
  `^`, `~`, `*` or `"npm"`; update a module by changing its version. Needs `@wawjs/cli` 26.2.0 or later.
- Fix a bug in a generic module in waw-packages (pull request, release), then raise its version here;
  do not copy the module into `server/`.
- `waw` is installed globally as `@wawjs/cli`. npm-sourced global modules are installed in isolated
  per-module folders under `node_modules/.waw/<name>/node_modules/@wawjs/waw-<name>`, not at repo
  root and not under the CLI install. Inspect those folders to read the module source.

## Boot check

CI (`.github/workflows/ci.yml`) starts this template on every pull request with the CLI and module versions it pins,
against a MongoDB service, and calls its routes: `.github/scripts/boot-check.mjs`. It checks that every version
is exact, every module installs at its pinned version, and that sign-up, login, the user, form and translate routes
answer, with translate writes refused to anonymous and non-admin callers. Run it locally with MongoDB running:
`npm install`, then `node .github/scripts/boot-check.mjs` (`WAW_TEST_MONGO` overrides the MongoDB address). Raise a
module version in `config.json` only in a pull request, so this check runs first. `.github/` is not copied to the org
copies of this template.

## WAW Runtime

WAW is a minimal Node.js runtime and module loader for Node `>=24`. The installed package reviewed
for this repo is `@wawjs/cli@26.2.1` (its `bin` is still `waw`).

Startup behavior:

1. WAW merges config in this order:
   - global WAW `config.json`
   - global WAW `server.json`
   - project `config.json`
   - project `server.json`
2. Later config values override earlier values.
3. Module discovery uses project `config.json` and project `server.json` to find `config.server`
   or the default `server` directory.
4. Global modules are resolved from project `config.modules`, a `{ "<name>": "<source>" }` map. The
   `<source>` selects how each module is fetched:
   - `"26.0.2"`: an exact version installs `@wawjs/waw-<name>` at that version (what this template uses);
     a changed version is installed on the next start. Ranges are refused.
   - `"@scope/pkg@1.2.3"`: that npm package at that exact version.
   - `"npm"`, a bare package name, or a git org alias (`waw`, `itkp`): deprecated, warned fallbacks.
5. Supported git org aliases:
   - `waw`: `https://github.com/WebArtWork/waw-{NAME}.git`
   - `itkp`: `git@github.com:IT-Kamianets/waw-{NAME}.git`
6. npm-sourced modules install into an isolated per-module prefix at
   `<installRoot>/node_modules/.waw/<name>/node_modules/<package>`, so installing one module never
   prunes a sibling. Git org aliases and the `core` fallback force-sync into the global CLI install
   under `@wawjs/cli/server/<name>`. A module's own `module.json` may declare a nested `modules`
   map, which WAW resolves recursively using that module's folder as the install root.
7. If no modules are found, WAW ensures `core` exists (force-synced from the `waw` git org).
8. Marker files such as `angular.json`, `react.json`, `vue.json`, and `wjst.json` can cause WAW to
   ensure matching global modules.
9. Modules are ordered using `before` / `after` constraints from `module.json`; `"*"` means all
   other modules except explicit opposite constraints. If ordering cycles, WAW falls back to
   descending `priority`.
10. Runtime loads each module `index.js` sequentially with a shared `waw` object.

Module dependencies declared in `module.json` are installed into that module directory with
`npm i --prefix ... --legacy-peer-deps --no-save --no-package-lock --no-fund --no-audit`. Do not
assume module dependencies are available from repo-root `node_modules`.

## Global Modules

### `waw-core`

Core is foundational but intentionally small.

Runtime additions:

- `waw.wait(ms)`
- `waw.http(hostname, port)`

Core also provides CLI workflows such as:

- `waw new`
- `waw add` / `waw a`
- `waw css`
- `waw sync`
- `waw version`
- `waw start` / `waw stop` / `waw restart` (PM2 process control; see below)
- `waw ai`

Core does not implement Express, Mongo, routing, CRUD, sessions, or business logic.

`waw ai` prints WAW and loaded-module `AI_INSTRUCTIONS.md` content when those files exist.

#### Process Management (PM2)

`waw start`, `waw stop`, and `waw restart` are thin wrappers over PM2. The `core` module bundles
`pm2` as its own dependency, so a global PM2 install is not required to run them (install PM2
globally only if you want `pm2 ls` / `pm2 logs` for inspection).

- `waw start` registers and starts a PM2 process:
  - process name: `config.name` (falls back to `config.title`, then the current working directory)
  - script: the global CLI runtime (`util.runtime.js`), so PM2 runs the same loader `waw` runs
  - tunables from optional `config.pm2`: `exec_mode` (default `fork`), `instances` (default `1`),
    and `memory` → PM2 `max_memory_restart` (default `800M`)
- `waw stop` runs `pm2 delete <name>`, which **removes** the process from PM2 entirely (not a pause).
- `waw restart` runs `pm2 restart <name>`.

For this project `config.name` is `wawDefault`, so PM2 registers the app under that name. To add the
app to PM2, run `waw start` from the repo root; to remove it, run `waw stop`. The bare `waw` command
(no subcommand) runs the app in the foreground under `nodemon` instead and does not touch PM2.

### `waw-sem`

Sem is the server engine.

Runtime additions:

- `waw.app`
- `waw.server`
- `waw.express`
- `waw.cors`
- `waw.router(basePath)`
- `waw.mongoose`
- `waw.ensure`
- `waw.role(roles, middleware)`
- `waw.next`
- `waw.block`
- `waw.socket`
- `waw.crud`

Sem behavior:

- Initializes Express and HTTP.
- Adds `/status`, returning `true`.
- Adds global CORS preflight handling and exposes `waw.cors`.
- Adds cookie parsing, method override, JSON and URL-encoded parsing with `10mb` limits.
- Adds secure/sameSite session middleware and, when Mongo is configured, Connect-Mongo session storage.
- If `waw.config.mongo` exists, builds `waw.mongoUrl` from URI strings, `uri`, SRV, hosts,
  credentials, TLS, replica set, auth source, and option passthrough, then connects Mongoose.
- Rotates session secrets weekly and persists them in project `server.json` under `secretKeys`, keeping up to 5 active keys.
- Initializes Socket.IO and forwards default `create`, `update`, `unique`, and `delete` events.
- Loads every module file ending with `collection.js` first.
- Loads every module file ending with `api.js` second.
- Calls `waw.crud.finalize()`.
- Starts listening on `waw.config.port`, defaulting to `8080`.

## Local Module Conventions

Each module usually contains:

- `module.json`: metadata, CRUD config, dependency declarations, ordering, and an optional nested
  `modules` map. A legacy `part.json` is auto-renamed to `module.json` on load when no `module.json`
  exists.
- `*.collection.js`: Mongoose model definitions; loaded before APIs.
- `api.js` or `*.api.js`: Express routes or `waw.crud.config(...)`; loaded after collections.

CRUD modules typically declare `crud` in `module.json`; Sem generates routes under:

```text
/api/<crudName>/create
/api/<crudName>/get
/api/<crudName>/fetch
/api/<crudName>/update
/api/<crudName>/unique
/api/<crudName>/delete
```

`waw.crud.config(part, config)` can override per-action behavior with:

- `required`
- `ensure`
- `query`
- `sort`
- `skip`
- `limit`
- `select`
- `populate`

The generated CRUD code stores these hooks on the shared `waw` object using predictable names such as `ensure_update_user`, `query_fetch_user_me`, and `select_fetch_user_me`.

Generated CRUD defaults are owner/moderator-oriented:

- `get`, `fetch`, and `update` use `moderators: req.user && req.user._id` unless a query hook overrides them.
- `delete` uses `author: req.user._id` unless a query hook overrides it.
- `create` calls a document `create(req.body, req.user, waw)` method when present.

Define explicit `ensure` and `query` hooks for public, admin, or project-specific access rules.

## Writing a Module Here

Rules for new and changed modules in this project. They describe how waw behaves **today**: keep the
current `/api/<name>/...` routes and the shared `waw` object. They follow the API ITKP priorities:
secure first, then stable, then convenient.

### Files

- `server/<name>/module.json`: name, `before`/`after`, `crud`, and `dependencies` (exact versions, no
  `^`) for a local module.
- `<name>.collection.js`: the Mongoose schema. `<name>.api.js` (or `api.js`): routes and
  `waw.crud.config(...)`. `waw add <name>` scaffolds all three.
- Routes only parse input, call a guard and answer. Put rules that other modules need on the shared
  `waw` object (`waw.User`, `waw.send`), and never `require` another module's files.

### Access: nothing is public by accident

- Every generated action runs `ensure` first. The default is `waw.ensure` (signed in). Name the
  access of each action in `waw.crud.config`, even when it is the default.
  - Public: `ensure: waw.next`. A public action **must** also set `query` (and `select`), because the
    default query is scoped to `req.user`, which is empty for visitors.
  - Role: `ensure: waw.role("admin")`. A user without the role gets `401` today (not `403`); leave it.
- Custom routes in `*.api.js` use the same guards: `waw.ensure` or `waw.role("a b")` as the middleware,
  never a check written inline that is easy to forget.
- Default queries scope records to the caller: `get`, `fetch`, `update` use `moderators`, `delete`
  uses `author`. Keep an owner (`author`) and a list of `moderators` on every owned resource, and
  keep them in any custom `query`. A record the caller may not touch must come back as "not found",
  never as someone else's data.
- Never trust ownership or roles from the body. Set `author`, `moderators` and `is` on the server.

Example of one module's access rules (in `<name>.api.js`):

```js
module.exports = async function (waw) {
	waw.crud.config("book", {
		get: [
			{
				// public list of published books, capped and without private fields
				ensure: waw.next,
				query: () => ({ published: true }),
				select: () => "name description url",
				limit: (req) => Math.min(Number(req.query.limit) || 20, 100),
			},
		],
		fetch: [{ ensure: waw.ensure }],
		update: [{ ensure: waw.ensure }, { name: "admin", ensure: waw.role("admin") }],
		delete: [{ ensure: waw.role("admin") }],
	});
};
```

### Input

- **Create** copies every schema field from `req.body` into the new document before your document
  `create(obj, user, waw)` method runs, so assigning the fields you want in `create` does not remove
  the others. To allow only some fields, rebuild the body in the create `ensure` hook, which runs first:
  `ensure: (req, res, next) => { req.body = { name: req.body.name }; waw.ensure(req, res, next); }`.
  In `create`, set owner fields from `user` and overwrite every sensitive field (`is`, `author`,
  `moderators`, status, price, flags) with a safe value.
- **Update** writes exactly the `keys` of its `update` entry and nothing else, so `keys` is the
  allowlist. A key missing from the body is cleared, so clients send every listed key. Give admin-only
  fields their own named update entry (`{ "name": "admin", "keys": [..., "is"] }`) with a guarded `ensure`.
- Use `required: ["field"]` for fields that must not be empty (answers `422`).
- Values from the body or query that go into a filter are strings only. Build it as
  `{ _id: String(req.body._id), ... }`; never put a body object in a query (it can carry `$ne`, `$gt`).
  `get` accepts `sort`, `skip` and `limit` from the query string, so also set `limit` and `sort`
  hooks that cap them.
- Lists must be bounded: define `limit: (req) => Math.min(Number(req.query.limit) || 20, 100)`.
  Never return a whole collection to the public.
- Return only what the caller needs: `select` hooks drop private fields (`password`, tokens,
  `email` of other users) from public and cross-user reads. Check `fetch` and `get` as well as
  `update`.

### Data

- Put types, `required`, `enum`, lengths and `trim` in the schema; the database is the last check.
- Add an index for every field a query filters or sorts on, and a `unique` index for a unique value:
  a duplicate key then answers `409` through the shared error handler (no check-then-insert).
- Keep documents small. A list that can grow without bound (comments, events, many members) is its own
  collection with a reference, not an array inside the document.
- `ObjectId` references use the model name (`ref: "User"`). A bad id answers `400` (cast error).

### Responses and errors

- Today waw answers with the document, a list, `true`, or `false` (the `waw.resp` wrapper returns its
  first argument only). Keep that shape; do not invent envelopes.
- Use the right status: `401` not signed in or no role, `404` not found, `422` validation, `409`
  conflict. A thrown error (also in an `async` route, Express 5 forwards it) reaches the shared
  handler: validation `422`, bad id `400`, duplicate key `409`, anything else `500` with no message.
  Do not catch an error only to answer `200` with `false`.
- Never put a stack trace, query, token or internal message in a response, and never log tokens,
  passwords or personal data.

### Secrets and configuration

- Keys, tokens and passwords live in `server.json` (gitignored) or environment variables, read
  through `waw.config.<key>`. Code, docs and examples name the key, never its value.
- A module that needs config stays off when the key is missing (as `cloudflare` and `telegram` do).

### Check before you commit

1. Start the project with `waw` (MongoDB running), then call every new or changed route **three times**: without a token, as an
   ordinary user, and as an admin. Anonymous and non-owner calls must fail or return only their own data.
2. Try a body that carries `is`, `author`, `moderators`, `_id` of another user's record, and a
   `{ "$ne": null }` value where an id or string belongs.
3. Check `get` without `limit`, and that no private field appears in any answer.
4. `.github/scripts/boot-check.mjs` (where present) boots the project and checks the shipped modules;
   add a check there for an access rule you add.

## This Repo's Main Modules

- `server/user`: auth, JWT cookie/header token handling, password reset, user CRUD.
- `form` (`@wawjs/waw-form`): form and form-component CRUD.
- `cloudflare` (`@wawjs/waw-cloudflare`): Cloudflare R2/S3-style upload intents, base64 upload, signed URLs, and `waw.base64ToUrl`. Off without a `cloudflare` config.
- `translate` (`@wawjs/waw-translate`): translation, phrase and language CRUD; writes need `admin`.
- `telegram` (`@wawjs/waw-telegram`): Telegram contact message endpoint and channel storage. Off without a `telegram` token.

## CLI Notes

- CLI commands are implemented by files named exactly `cli.js` inside modules.
- WAW scans modules from last to first for CLI commands, so later modules can override earlier ones.
- `waw ai` prints an AI-oriented description of WAW and installed modules when available in the active WAW runtime.

## Security Notes

- Treat `server.json` and sensitive parts of `config.json` as secret-bearing files.
- Do not print or repeat real API keys, signing keys, session secrets, payment tokens, mnemonics, webhook secrets, or Telegram bot tokens in responses.
- If secrets appear committed or shared, recommend rotation instead of copying them into chat.

## Engineering Guidance

- Prefer existing WAW module patterns over introducing a new framework structure.
- When adding a model, place it in `*.collection.js`.
- When adding routes, place them in `api.js` or `*.api.js`.
- When adding conventional CRUD, prefer `module.json` plus `waw.crud.config(...)`.
- Remember that module-specific dependencies are installed inside the module folder, not necessarily at repo root.
- To read runtime source, inspect the globally installed `@wawjs/cli` package and the npm-sourced
  modules under `node_modules/.waw/<name>/node_modules/@wawjs/waw-<name>`.
