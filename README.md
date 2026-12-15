# Vault for Bitwarden (community, self-hosted)

**Unofficial, not affiliated with or endorsed by Bitwarden, Inc.** Bitwarden is a trademark of Bitwarden, Inc. This project does not use Bitwarden's logo or other brand assets.

A community plugin for the Cursor and Grok Bot marketplace. It connects the agent to a [Bitwarden](https://bitwarden.com) or [Vaultwarden](https://github.com/dani-garcia/vaultwarden) vault through a [vaultgate](https://github.com/adamrowles1996/vaultgate) server **you** host. The plugin's only setting is the URL of that server. Sign-in is OAuth on your server. The Bitwarden master password and API key are never plugin settings and are never sent to Grok Bot.

```
You ──HTTPS──▶ your vaultgate ──▶ your Bitwarden or Vaultwarden vault
                 ▲
                 └── OAuth 2.1 (you approve the scopes)
```

Author: Francesco ([andreolf](https://github.com/andreolf)). License: MIT.

## What it is

| Piece | Role |
| --- | --- |
| This plugin | Tells Grok Bot or Cursor where your MCP server is, and how to use the vault tools. |
| vaultgate | The remote MCP server. Apache-2.0. You run it. It holds the vault session and is its own OAuth 2.1 authorization server. |
| Your vault | bitwarden.com, bitwarden.eu, self-hosted Bitwarden, or Vaultwarden. Connected once, on vaultgate's Vault page. |

The server entry is `vaultgate` in [`mcp.json`](mcp.json). Its URL is `${BW_MCP_URL}`, the same per-user URL pattern as the NetSuite and Rippling plugins. There is no local `stdio` command. Grok Bot plugins connect over HTTPS, and a hosted agent cannot run a process beside your vault.

This plugin does **not** include or depend on the official `@bitwarden/mcp-server`. That server is GPL-3.0. Marketplace terms forbid copyleft, and Bitwarden says not to host that server in the cloud. Do not point `BW_MCP_URL` at a cloud copy of it. Confirm the current terms again before you submit; the terms page was not re-read for this release.

## The security trade-off

Grok Bot's built-in 1Password fill keeps the secret on the fill path, so the model does not receive the password. This plugin cannot do that.

vaultgate's `get_secret` tool returns the field value as the tool result. That result is model context. A revealed password, TOTP code, note, or hidden field can therefore remain in the conversation transcript and in client logs. Revoking the OAuth client does not remove a secret that was already revealed.

What stays off that path:

- `vault:read` tools return metadata. Usernames and URIs are included. Passwords, notes, and hidden values are not.
- `create_item` and `update_item` with `generate_password: true` store a new password and do not return it.
- vaultgate can also *use* a credential at a target you define (HTTP, SQL, SSH, and others) without handing it to the agent. That actions layer is off by default and is not what these skills do. See vaultgate's [actions guide](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/actions.md) if you want that instead of reveal.

The skills tell the agent to search first, reveal only the one field a task needs, never repeat a secret in chat or logs, and ask before any create, edit, or delete.

You are trusting three things: the host you run vaultgate on, the OAuth consent you approve, and the agent client that receives tool results. Give the client the smallest scope that does the job.

## Self-hosting

vaultgate's own guide is the source of truth: [Install with Docker Compose](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/install-docker-compose.md). These notes were checked against vaultgate **0.1.0-rc.40** (release candidate; GitHub tag `v0.1.0-rc.40`) on 2026-12-15. The container tag string was not confirmed against the registry. Pin a release you have read. Do not assume `latest`.

You need a VM with Docker Engine and Compose, a DNS name, and ports 80 and 443 open to the internet. Grok Bot cloud agents connect from Cursor's network, not from your laptop. A private-only address will not work for them.

```bash
git clone https://github.com/adamrowles1996/vaultgate.git
cd vaultgate
cp .env.example .env
```

Set in `.env`:

- `VAULTGATE_DOMAIN` — hostname Caddy serves, such as `vault.example.com`.
- `VAULTGATE_PUBLIC_URL` — `https://vault.example.com`, no path and no trailing slash. Tokens are bound to this origin.
- `VAULTGATE_VERSION` — image tag for `ghcr.io/adamrowles1996/vaultgate`.
- Leave `VAULTGATE_ENABLE_WRITE_SCOPE` at `false` until you actually want the agent to create or change items.

```bash
mkdir -p secrets
head -c 32 /dev/urandom | base64 > secrets/vaultgate_secret_key
touch secrets/bw_password secrets/bw_client_secret
chmod 0400 secrets/* && sudo chown 10001 secrets/*
docker compose up -d
```

The Bitwarden files are mounted even when empty. Empty means "not set". Connect the vault in the browser on the console **Vault** page after first-run, instead of putting the master password in a file the agent might see. The container runs as uid 10001. Back up `secrets/vaultgate_secret_key` with the `vaultgate-data` volume. Without the key, the saved vault connection cannot be decrypted.

First start logs a one-time `https://<domain>/setup?token=…` URL. Create the operator there (email, password, authenticator). That password is vaultgate's operator login. It is not your Bitwarden master password. Keep the recovery codes outside this vault.

On **Vault**, enter the Bitwarden server (blank for bitwarden.com), the personal API key from **Settings → Security → Keys**, and the master password. vaultgate stores that connection encrypted. Details: [first run](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/first-run.md).

Checks:

| URL | Expected |
| --- | --- |
| `https://<domain>/healthz` | `{"status":"ok"}` as soon as the process listens |
| `https://<domain>/readyz` | `200` when the vault is unlocked; `503` with `failing` otherwise |
| `https://<domain>/mcp` | `401` with `WWW-Authenticate` until you complete OAuth. This is the MCP URL. |

TLS is terminated by Caddy in the Compose file. Port 8080 is not published.

## Setup in the plugin

1. Install **Vault for Bitwarden (community, self-hosted)**.
2. Set **Vault MCP server URL** (`BW_MCP_URL`) to `https://<domain>/mcp`. No trailing slash. Not the Bitwarden cloud URL, and not the vaultgate console URL.
3. Connect. There is no client id or client secret to paste. vaultgate issues no client secrets.

OAuth, checked against vaultgate's [OAuth spec](https://github.com/adamrowles1996/vaultgate/blob/main/docs/spec/03-oauth.md) and [tools guide](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/tools-and-scopes.md) at 0.1.0-rc.40:

| Item | Value |
| --- | --- |
| Transport | Streamable HTTP. `POST /mcp` (`GET` and `DELETE` as the SDK transport uses them). Registry form: `https://{your host}/mcp`. |
| Authorization server | The vaultgate origin itself. Public clients only. PKCE `S256`. `token_endpoint_auth_method`: `none`. |
| Discovery | `/.well-known/oauth-protected-resource` and `/.well-known/oauth-protected-resource/mcp`. Authorization server metadata at `/.well-known/oauth-authorization-server`. |
| Endpoints | `GET`/`POST /oauth/authorize`, `POST /oauth/token`, `POST /oauth/revoke`, `POST /oauth/register`. |
| Client registration | Dynamic registration, Client ID Metadata Documents, or a client you pre-register. |
| Redirect URIs vaultgate accepts | `https://` URIs, and loopback `http://localhost`, `http://127.0.0.1`, `http://[::1]` on any port. Any other scheme is rejected at registration. |
| Tokens | Access token about 1 hour. Refresh token about 30 days, rotated on use. Replay of an old refresh token revokes the family. |

The consent page is **Allow access to your vault?**. Check the redirect host. Clients registered dynamically are not pre-vetted. **Deny** if the host is not one you expect.

Cursor's plugin docs say variable values are entered under Plugins → Configure. Whether Grok Bot's Configure screen accepts a URL variable the same way was **not** verified. See [Unverified](#unverified).

### Redirect URIs and Grok Bot

vaultgate will not register a client whose redirect list contains a non-https, non-loopback URI. Community reports of Grok Bot's dynamic registration include all three of these in one request:

- `https://www.cursor.com/agents/mcp/oauth/callback`
- `http://localhost:8787/callback`
- `cursor://anysphere.cursor-mcp/oauth/callback`

The `cursor://` URI does not meet vaultgate's redirect rule. If Grok Bot still sends it, registration fails before the consent page. That pairing was **not** tested live for this plugin. Do not relax vaultgate's redirect checks to get past it. If Connect fails, read `docker compose logs vaultgate` and the error page. A mismatch between `VAULTGATE_PUBLIC_URL` and the URL you typed causes a 401 loop after consent, which is a different failure: the token's resource is `${VAULTGATE_PUBLIC_URL}/mcp` exactly.

Disconnect from the console **Agents** page (`/account/agents`) to revoke a client. Removing the plugin does not revoke the server-side tokens. Do both.

## Scopes

No scope implies another. `tools/list` shows only tools the token may call.

| Scope | Allows | Default on vaultgate 0.1.0-rc.40 |
| --- | --- | --- |
| `vault:read` | Search and list items, folders, and collections. Item summaries without secrets. | On. The consent page does not let you untick it. |
| `vault:generate` | `generate_password` and `generate_passphrase`. Nothing is stored. | On. Leave it on if you want generated passwords. |
| `vault:reveal` | `get_secret`: one field of one item per call (password, current TOTP code, notes, hidden fields). Audited. | Offered, and ticked on the consent page by default. **Untick it** unless you need a secret read into the agent. |
| `vault:write` | Create, update, move, and trash items. Create folders. | **Not offered** until `VAULTGATE_ENABLE_WRITE_SCOPE=true` and a restart. Existing consents are not widened; disconnect and connect again to add it. |

A sensible first consent is `vault:read` plus `vault:generate`, with reveal and write left off. Add reveal only for a sign-in or a lookup that needs one field. Add write only when you want the agent to save items, and confirm each write in chat as well.

Organisation writes also need the organisation id in `VAULTGATE_WRITE_ORGANIZATIONS`. Empty, the default, means the agent can write only to the personal vault, and only if write is on.

Tool names the skills use: `vault_status`, `search_items`, `get_item`, `list_folders`, `list_collections`, `get_secret`, `generate_password`, `generate_passphrase`, `create_item`, `update_item`, `trash_item`, `create_folder`. Full request and response shapes: [tools and scopes](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/tools-and-scopes.md).

## Skills

| Skill | When it applies |
| --- | --- |
| `setup-vaultgate` | Deploy vaultgate, set `BW_MCP_URL`, choose scopes, disconnect. |
| `look-up-login` | Find a login from metadata. Reveal at most the one field you named. |
| `generate-and-save-password` | Generate a password, then save an item only after an explicit yes. Prefer storing with `generate_password: true` so the password is never returned. |
| `fill-login` | Type a username, and only if the page asks, a password or TOTP code, without echoing the secret. |

## Unverified

Checked by reading vaultgate's repository (README, Compose file, `.env.example`, `server.json`, OAuth spec, tools guide, install and connect guides) and the Cursor plugin schema and the NetSuite, Rippling, and Grok Bot plugin manifests in `cursor/plugins`. Not checked against a live client.

- Whether Grok Bot's Configure screen substitutes `BW_MCP_URL` into `mcp.json` the way Cursor does for `NETSUITE_MCP_URL` and `RIPPLING_MCP_URL`. The manifest follows those plugins (`type: http`, `url: ${…}`). It does not set `placement`. Grok-hosted plugins sometimes set `placement: server` on a fixed vendor URL. Whether Grok Bot requires that field for a server you host was not verified, so it is omitted.
- Whether Grok Bot completes OAuth against vaultgate. vaultgate's redirect rule and the redirect URIs reported for Grok Bot may conflict. See [Redirect URIs and Grok Bot](#redirect-uris-and-grok-bot).
- The `ghcr.io` image tag for release `v0.1.0-rc.40` (the registry requires authentication, so the tag string was not listed).
- A live call to `/mcp`, the consent page, or any tool. Behaviour above is from vaultgate's docs and spec at 0.1.0-rc.40, which is still a release candidate.
- `minClientVersions` uses values already shipped in the marketplace: Cursor `3.19.0` (the NetSuite and Rippling floor for a per-user URL) and Grok Bot / `sand` `0.49.0` (the floor on Grok Bot plugins such as `finance` and `shopify-store`). `sand` is the deprecated client id for Grok Bot. It is not proven that `0.49.0` is the first Grok Bot build that accepts a URL variable.

## Submission checklist

Docs: [Plugins reference](https://cursor.com/docs/reference/plugins) (updated 2026-12-09). Publish at [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish). The publish page is a client-rendered form; its fields beyond "submit the repository link" were not readable from the docs. A reviewer on the Grok Build team reviews the submission.

Before you submit:

- [x] `.cursor-plugin/plugin.json` with `name` `vault-for-bitwarden` (lowercase kebab-case).
- [x] `displayName` does not present this as a Bitwarden product. Disclaimer at the top of this file.
- [x] `mcp.json` is HTTPS-shaped. The only `${VAR}` is `BW_MCP_URL`, declared in `variables`. No `stdio` command. No secret value in the repo. This plugin has no password setting; `writeOnly` and `format: password` are how other plugins mark a secret (see Oracle Fusion in `cursor/plugins`) and are intentionally unused here.
- [x] Logo committed at `assets/logo.svg` and referenced by a relative path. Original mark, not the Bitwarden shield.
- [x] Four skills, each with `name` and `description` frontmatter. No rules, hooks, commands, or agents.
- [x] README, `CHANGELOG.md`, and MIT `LICENSE`.
- [x] Paths in the manifest are relative and stay inside the plugin.
- [x] This repository is one plugin at the root. It has no `.cursor-plugin/marketplace.json`, which is only required for a multi-plugin repository.
- [ ] Push the repository so it is public. The marketplace submit flow asks for the repository link.
- [ ] Confirm current marketplace terms yourself, including the copyleft ban and trademark rules, immediately before submitting. This tree vendors neither GPL code nor vaultgate.
- [ ] Install the plugin against a vaultgate you control and complete OAuth once. Treat a failed registration as a product bug to report, not as a reason to accept a `cursor://` redirect inside vaultgate.
- [ ] If the listing should be hidden from Cursor or from Grok Bot, change `minClientVersions` (`"never"` hides a client) and submit that.

Validated locally with `scripts/validate-template.mjs` from [cursor/plugin-template](https://github.com/cursor/plugin-template) and with Ajv against [`schemas/plugin.schema.json`](https://github.com/cursor/plugins/blob/main/schemas/plugin.schema.json) from `cursor/plugins`. The template script expects a marketplace manifest, so it was run with a temporary one-plugin marketplace pointing at this directory and that file was not kept.
