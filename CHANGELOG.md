# Changelog

## 2026-12-27

- `@inkeep/open-knowledge` 0.89.20 → 0.89.23, the newest 0.x release. Patch releases only:
  checkpoints and document history work again after the project folder is moved (0.89.21), and
  full-text search ranks a page with all the search words in its body ahead of one matching a single
  word in the title, and shows the matching passage (0.89.23). 0.89.22 is a desktop change.
- The `ok` image installs from a committed lockfile. `ok/package.json` and `ok/package-lock.json`
  pin the whole tree (196 entries) and the Dockerfile runs `npm ci` in place of
  `npm install -g`. The package takes 19 of its 20 dependencies on `^` ranges, so the same pinned
  version could install a different tree from one build to the next. The build stops if
  `OK_VERSION` in the Dockerfile and the version in `package.json` differ.
- **Not moved to OpenKnowledge 1.x, on purpose.** 1.0 (2026-12-18) is a different npm package,
  `@inkeep/openknowledge`, with a different command (`openknowledge`), and it removed remote
  control: `--bind`, `--external-url`, `OK_EXTERNAL_URL`, `OK_ALLOW_EXTERNAL` and `OK_BIND` are gone,
  a server accepts connections only from its own computer, and upstream points to OpenKnowledge
  Cloud for access from anywhere else. It cannot run behind this gateway. See "Why this stays on
  0.89" in the README.
- Known and not fixable on this line: `simple-git` 3.36.0 has two advisories (GHSA-x6jw-m9v5-85vh,
  GHSA-v5rq-49vh-5v5c) whose fix is only in `simple-git` 4. 0.89.20 had the same dependency.
- The links to upstream's remote-control documentation now point at the 0.89.23 source, because the
  documentation site dropped those pages.
- `caddy` and `oauth2-proxy` are unchanged (2.11.9, v7.15.6).

### Upgrading an existing deployment

Nothing to change. The variables and the `/data` layout are the same, and the git repository on the
volume is kept. Only the `ok` service rebuilds.

Rehearsed on Railway on 2026-12-27 with two one-click copies of the published template:

- **In place:** on 0.89.20, two linked documents were written through `/mcp`, one was edited and a
  checkpoint saved. The `ok` service was then redeployed from this version: `npm ci` added 174
  packages (the same count as the old `npm install -g`), the build's own check printed `0.89.23`,
  the healthcheck ran and passed. Both files on the volume had the same SHA-256 as before, search
  found the old text, history still listed the old checkpoint, and a new document, an edit, a second
  checkpoint and a two-word search all worked.
- **Fresh:** the `ok` service of a second copy got a new empty volume and started on this version.
  The log shows `/data is not initialised. Running ok init`, then `open-knowledge v0.89.23`; a
  restart then started directly on the existing project. Write, edit, checkpoint, search and history
  worked.
- On both, from inside the `ok` container with the public host name: `/readyz` and `/healthz` 200,
  the editor page 200, `/collab` upgrades to a WebSocket (101), and a foreign `Host` gets 403. From
  outside: `/up` 200, `/` and `/collab` redirect to Google, `/mcp` 401 without the token and with a
  wrong one, 200 with `MCP_TOKEN` (19 tools). `@parcel/watcher` and the keyring module load.
- Not covered: a real Google sign-in. The copies used a placeholder OAuth client, so the browser
  path was checked up to the redirect to Google and, behind it, directly against the server.

## 2026-12-02

- `@inkeep/open-knowledge` 0.89.7 → 0.89.20. Patch releases only. The ones that reach this server:
  an agent binary without a published checksum needs approval every time it runs (0.89.8), a page
  moved or renamed onto a name already open in an editor keeps its body (0.89.14), comments follow a
  document across a filesystem rename (0.89.17), opening a page no longer rewrites the indentation of
  nested components shown as raw source (0.89.19), and the project skill marks new research as draft
  (0.89.20). The rest are desktop and Windows fixes.
- `caddy` and `oauth2-proxy` are unchanged (2.11.9, v7.15.6 are still the latest).

### Upgrading an existing deployment

Nothing to change. The variables and the `/data` layout are the same, and the git repository on the
volume is kept.

## 2026-11-16

- `@inkeep/open-knowledge` 0.89.0 → 0.89.7, `caddy` 2.11 → 2.11.9 (now pinned to the patch release),
  `oauth2-proxy` v7.15.5 → v7.15.6.

## 2026-11-02

- `@inkeep/open-knowledge` 0.86.16 → 0.89.0. Upstream security fixes in this range include a Content-Security-Policy on the web app shell, trusted origins required for private skills, contained skill refresh paths, and embedding credentials kept in OS credential storage.
- The server has no OS keychain in a container, and upstream reports a fallback when none is available. This template configures no embedding credentials, and a fresh 0.89.0 deploy logged no credential errors.

### Upgrading an existing deployment

Nothing to change. The git repository on the volume is kept.

## 2026-10-15

- `@inkeep/open-knowledge` 0.71.13 → 0.86.16. Upstream security fixes in this range include refusing
  incoming symlinks into private state (on sync pull and elsewhere), refusing opaque-origin writes and
  non-JSON bodies on the local `/api`, withholding `.git`/`node_modules` under skill roots, closing
  ways around the read-only command grant, and Next.js 16.3.8 for its September security release.
- `oauth2-proxy` v7.15.4 → v7.15.5: no panic on a short GCM ciphertext, Microsoft Graph errors
  surfaced during Entra group overage, Bitbucket API auth fix.
- Agents using `/mcp`: the `conflicts` and `resolve_conflict` tools from 0.71 are no longer listed in
  0.86. The other tools, including `write`, `edit`, `search`, `history` and `exec`, are unchanged.

### Upgrading an existing deployment

Nothing to change by hand: the variables and the `/data` layout are the same. Verified locally with
the template's entrypoint: a 0.71.13 project with a document written through `/mcp` was opened by
0.86.16, the document read back and was found by search, and new writes worked. A fresh 0.86.16
volume still initialises with `ok init --no-mcp --no-skills`, the host check still refuses a proxied
request whose host is not `OK_EXTERNAL_URL`, and `/collab` upgrades to a WebSocket. On the first
start after the update the server logs that it replaced a stale lock file left by the previous
container; that is expected.

## 2026-09-14

Initial template.

- Three services: `caddy` (public gateway), `oauth2-proxy` (Google sign-in) and `ok` (the server,
  volume at `/data`), implementing the recipe from upstream's remote-control documentation.
- `@inkeep/open-knowledge` pinned to 0.71.13; upstream publishes to npm many times a day.
- `caddy:2.11-alpine` and `oauth2-proxy:v7.15.4` — upstream's recipe floats the majors (`caddy:2`,
  `oauth2-proxy:v7`); pinned to the current stable minor of each.
- `OK_BIND=::` and `OAUTH2_PROXY_HTTP_ADDRESS=[::]:8080` for Railway's IPv6-only private network.
  oauth2-proxy's default `:4180` deploys, logs a clean start, then stops the container with no error,
  because the health check probes the port the platform expects.
- `PORT` baked into the images rather than set as a service variable, so template generation cannot
  null it into a required composer field.
- Caddy answers `/up` itself for the platform health check, so the probe never meets a redirect.
- `ok` pinned to one replica: the collaboration server is single-writer per volume.
- Per-service `watchPatterns`, so a documentation commit does not rebuild every service and
  restart live editing sessions.
