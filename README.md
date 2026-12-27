# OpenKnowledge on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openknowledge?referralCode=YqmMB-&utm_medium=integration&utm_source=template&utm_campaign=generic)

Self-host [OpenKnowledge](https://openknowledge.com) 0.89, an AI-native Markdown knowledge base with a
live collaborative editor and an MCP endpoint that Claude, Cursor and other agents connect to
directly. Your notes are a real git repository on a volume you own.

This template follows upstream's own [authentication recipe](https://github.com/inkeep/openknowledge/blob/v0.89.23/docs/content/remote-control/authentication.mdx):
the server never faces the internet, and a proxy pair in front of it gives browsers a Google login
and agents a bearer token.

## What gets deployed

| Service | Image | Public | Purpose |
|---|---|---|---|
| `caddy` | `caddy:2.11.9-alpine` | **yes** | The only way in. Bearer-token gate on `/mcp`, everything else to the login |
| `oauth2-proxy` | `quay.io/oauth2-proxy/oauth2-proxy:v7.15.6` | no | Google login for the browser editor |
| `ok` | `node:24-slim` + `@inkeep/open-knowledge` 0.89.23 | no | The server, editor, `/collab` WebSocket and `/mcp`. Volume at `/data` |

`ok` and `oauth2-proxy` have no domains at all. Caddy is the only route to either.

## Before you deploy: create a Google OAuth client

The editor is protected by a Google login, so the template needs a client. In the
[Google Cloud console](https://console.cloud.google.com/apis/credentials), under APIs and Services
then Credentials, create an OAuth client ID of type **Web application** — configure the consent
screen first if that project has none. Give it any placeholder redirect URI for now, and keep the
client ID and secret: they are `OAUTH2_PROXY_CLIENT_ID` and `OAUTH2_PROXY_CLIENT_SECRET`.

After deploying, set the client's redirect URI to
`https://YOUR-CADDY-DOMAIN/oauth2/callback`, using the domain Railway gave the `caddy` service.
This order matters: the domain does not exist until the first deploy.

## Using a provider other than Google

Google is the default. To sign in with a different provider, override `OAUTH2_PROXY_PROVIDER` on
the `oauth2-proxy` service and replace `OAUTH2_PROXY_CLIENT_ID` / `OAUTH2_PROXY_CLIENT_SECRET`
with the credentials of an application registered with that provider. OIDC-based providers also
need `OAUTH2_PROXY_OIDC_ISSUER_URL`. The environment variables are documented in oauth2-proxy's
[configuration overview](https://github.com/oauth2-proxy/oauth2-proxy/blob/v7.15.6/docs/docs/configuration/overview.md).

GitLab, for example ([provider documentation](https://github.com/oauth2-proxy/oauth2-proxy/blob/v7.15.6/docs/docs/configuration/providers/gitlab.md)):

```bash
OAUTH2_PROXY_PROVIDER=gitlab
OAUTH2_PROXY_OIDC_ISSUER_URL=https://gitlab.com
OAUTH2_PROXY_GITLAB_GROUPS=your_gitlab_group
OAUTH2_PROXY_EMAIL_DOMAINS=*
```

Register the GitLab application with the `openid`, `profile` and `email` scopes. For a self-hosted
GitLab, use its own URL as the issuer. `OAUTH2_PROXY_GITLAB_GROUPS` takes comma-separated group
slugs; with the `*` email domain, access control rests on that group restriction, so restrict
`OAUTH2_PROXY_EMAIL_DOMAINS` instead if you do not use groups. The redirect URI is unchanged:
`https://YOUR-CADDY-DOMAIN/oauth2/callback` on the public Caddy domain, exactly as above.

## First run

1. Deploy with the Google client ID and secret. The `ok` image builds from source, so allow a few
   minutes.
2. Set the OAuth redirect URI as above, then open the `caddy` service's URL and sign in.
3. To connect an agent, point it at `https://YOUR-CADDY-DOMAIN/mcp` and send `MCP_TOKEN` from the
   `caddy` service's variables as a bearer token.

## Variables

| Service | Variable | Default | Purpose |
|---|---|---|---|
| `oauth2-proxy` | `OAUTH2_PROXY_CLIENT_ID` | **you supply** | Google OAuth client ID |
| `oauth2-proxy` | `OAUTH2_PROXY_CLIENT_SECRET` | **you supply** | Google OAuth client secret |
| `oauth2-proxy` | `OAUTH2_PROXY_EMAIL_DOMAINS` | **you supply** | Comma-separated email domains allowed to sign in, e.g. `example.com`. `*` lets in any Google account. |
| `caddy` | `MCP_TOKEN` | generated (48 hex) | Bearer token agents send to reach `/mcp` |
| `ok` | `OK_ALLOW_EXTERNAL` | `1` | Exposure consent. The server refuses to serve a proxied request without it. |

`OK_EXTERNAL_URL`, the redirect URL, the cookie secret and the private hostnames are all set by
reference or generated.

**`OAUTH2_PROXY_EMAIL_DOMAINS` has no default — the deploy form requires a value.** `*` means any
Google account can sign in and edit.

A domain allowlist cannot express a single person. If you sign in with a personal `@gmail.com`
address, the only value that works is `gmail.com`, which admits every Gmail user — no better than
`*`. Use a Google account on a domain you control. Restricting to specific addresses instead would
need oauth2-proxy's `--authenticated-emails-file`, which this template does not currently wire up.

## Why it is shaped this way

Four rules from upstream's proxy documentation drive the whole configuration, and getting any of
them wrong produces a deployment that looks fine and is not:

- **The server refuses proxied requests without consent.** Any request carrying a forwarding header
  gets `403 Proxied request refused` unless both `OK_ALLOW_EXTERNAL` and `OK_EXTERNAL_URL` are set.
  Every proxy stamps such a header, so the pair is a prerequisite rather than an option.
- **`Host` must reach the server unchanged.** It is compared against `OK_EXTERNAL_URL`, and a
  mismatch is a `403`. Caddy forwards the client's host with `header_up Host {host}`.
- **`X-Forwarded-Proto: https` must be set.** TLS ends at Railway's edge, so the hop to the server is
  plain HTTP. Without the header the server hands the editor a `ws://` socket, the browser blocks it
  as mixed content, and the editor loads but never syncs.
- **`/mcp` must not be buffered.** It is a server-sent-event stream. Caddy streams by default, and
  `/mcp` bypasses oauth2-proxy entirely so the login layer cannot interrupt it.

Two more Railway specifics: `OK_BIND=::` and `OAUTH2_PROXY_HTTP_ADDRESS=[::]:8080` because the
private network is IPv6-only — note that is not oauth2-proxy's default `4180`, which Railway starts
and then stops as unhealthy with nothing in the container's own log — and the `ok` service stays at
**one replica** because the collaboration server is single-writer: two replicas silently write to
the same volume.

## Rebuilds

Each service watches only its own directory, so editing this README or the changelog does not
rebuild anything and does not interrupt anyone's editing session.

## Bumping OpenKnowledge

The version is pinned in two places that must agree, and the whole dependency tree is pinned by a
lockfile, because the package takes its own dependencies on `^` ranges:

1. Set the version in `ok/package.json` and in `OK_VERSION` in `ok/Dockerfile`. The build stops if
   they differ.
2. In `ok/`, run `npm install --package-lock-only --ignore-scripts` and commit the new
   `package-lock.json`. The image installs it with `npm ci`.

### Why this stays on 0.89

OpenKnowledge 1.0 (2026-12-18) is published as a different package, `@inkeep/openknowledge`, and
it removed what this template is built on. Upstream's
[list of removed features](https://openknowledge.com/docs/reference/local-host-upgrade) says: remote
control through `start --bind` or `--external-url` is gone, a local server cannot be reached from
another device, and access from elsewhere goes through OpenKnowledge Cloud. `OK_EXTERNAL_URL`,
`OK_ALLOW_EXTERNAL` and `OK_BIND` no longer exist in the 1.x source. So 1.x cannot run behind this
gateway, and 0.89.23 is the newest release that can. Expect no new features on this line.

The 0.89 tree carries `simple-git` 3.36.0, which has two advisories about its unsafe-operation guard
(GHSA-x6jw-m9v5-85vh and GHSA-v5rq-49vh-5v5c). The fix exists only in `simple-git` 4, outside the
range the package accepts, so `npm audit` on `ok/package-lock.json` reports them and will keep
doing so. Nothing reaches the server without the sign-in or `MCP_TOKEN`: treat everyone you admit
as trusted with the whole knowledge base, and keep that list short.

## Component licenses

The wrapper files here are MIT (see `LICENSE`). OpenKnowledge is GPL-3.0-or-later, Caddy is Apache-2.0,
and oauth2-proxy is MIT.
