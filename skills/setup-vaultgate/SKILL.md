---
name: setup-vaultgate
description: Deploy vaultgate with Docker Compose behind HTTPS and connect this plugin with OAuth. Use when the user is installing, connecting, scoping, or disconnecting a self-hosted Bitwarden or Vaultwarden vault.
---

# Set up a self-hosted vault

This plugin talks to a [vaultgate](https://github.com/adamrowles1996/vaultgate) server the user runs. It does not talk to Bitwarden cloud, and it does not take a master password. The only plugin setting is `BW_MCP_URL`.

Unofficial, not affiliated with or endorsed by Bitwarden, Inc.

Do not ask the user to paste a master password, Bitwarden API key, or vaultgate operator password into the chat. If one appears, tell them to rotate it and continue without repeating it. Do not enable writes, reveal, or the actions layer unless they ask.

## Deploy

Follow vaultgate's [Docker Compose guide](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/install-docker-compose.md). These steps match that guide and vaultgate 0.1.0-rc.40. The container image tag string was not checked against the registry; use the tag from the release they choose.

The host needs Docker Engine, the Compose plugin, a DNS name, and ports 80 and 443 reachable from the public internet. Grok Bot cloud agents connect from Cursor's network, not from the user's laptop, so a server that is only on a private network will not connect for them.

```bash
git clone https://github.com/adamrowles1996/vaultgate.git
cd vaultgate
cp .env.example .env
```

In `.env` set:

- `VAULTGATE_DOMAIN` to the hostname, such as `vault.example.com`.
- `VAULTGATE_PUBLIC_URL` to `https://` plus that same hostname, with no path and no trailing slash.
- `VAULTGATE_VERSION` to the image tag of a release they have read. The GitHub release tag checked for this plugin is `v0.1.0-rc.40`. Leave `VAULTGATE_ENABLE_WRITE_SCOPE` at its default `false`.

Create the secret files and do not put their contents in the chat. Leave the Bitwarden files empty so the vault is connected later in the browser:

```bash
mkdir -p secrets
head -c 32 /dev/urandom | base64 > secrets/vaultgate_secret_key
touch secrets/bw_password secrets/bw_client_secret
chmod 0400 secrets/* && sudo chown 10001 secrets/*
docker compose up -d
```

`https://<domain>/healthz` returns `{"status":"ok"}` once the process is listening. Open the one-time `https://<domain>/setup?token=…` URL from `docker compose logs vaultgate` and create the operator account with an authenticator. That password is vaultgate's login, not the Bitwarden master password. Store the recovery codes outside the vault.

On the console **Vault** page, connect Bitwarden or Vaultwarden: server (empty for bitwarden.com, `bitwarden.eu`, or the `https://` address of a self-hosted server), the API key client id and secret from Bitwarden's **Settings → Security → Keys**, and the master password. Those values stay on this host, encrypted under `secrets/vaultgate_secret_key`. Back that file up with the data volume.

`/readyz` returns 200 when the vault is unlocked. Full first-run detail is in vaultgate's [first-run guide](https://github.com/adamrowles1996/vaultgate/blob/main/docs/guides/first-run.md).

## Connect the plugin

Set `BW_MCP_URL` to the public origin plus `/mcp`, with no trailing slash. Example: `https://vault.example.com/mcp`. It must be the same origin as `VAULTGATE_PUBLIC_URL`.

That path is vaultgate's Streamable HTTP MCP endpoint (`POST /mcp`). A different path, an `http://` URL, or a trailing slash will not match the resource the token is bound to. If `VAULTGATE_PUBLIC_URL` and `BW_MCP_URL` disagree, vaultgate rejects the token.

There is no client secret to enter. vaultgate is its own OAuth 2.1 authorization server and accepts public clients only (PKCE `S256`, `token_endpoint_auth_method` `none`). It supports dynamic client registration, Client ID Metadata Documents, and pre-registered clients. Discovery is at `/.well-known/oauth-protected-resource` (also `/.well-known/oauth-protected-resource/mcp`) and `/.well-known/oauth-authorization-server`.

When the user connects, their browser signs in as the operator (password plus authenticator) and opens **Allow access to your vault?**. Read the redirect host before allowing. Deny anything they do not recognise.

## Choose scopes

No scope implies another. `vault:read` stays on; the consent page does not allow unticking it. Recommend this consent:

| Scope | Recommendation |
| --- | --- |
| `vault:read` | Leave on. Search and metadata only; no secret values. |
| `vault:generate` | Leave on if they want generated passwords. Nothing is stored. |
| `vault:reveal` | Untick unless a task must read one secret field. The server offers it, and the consent page ticks it by default. |
| `vault:write` | Leave off. It is not offered until `VAULTGATE_ENABLE_WRITE_SCOPE=true` and the service is restarted. Existing consents are not widened; disconnect and connect again to add it. |

`vault:reveal` and `vault:write` are marked sensitive. Turn write on only when they explicitly want items created or changed, and say so before changing the env file.

vaultgate accepts only `https://` redirect URIs, plus loopback `http://localhost`, `http://127.0.0.1`, and `http://[::1]`. It rejects every other scheme. Community reports of Grok Bot's registration include `cursor://anysphere.cursor-mcp/oauth/callback` together with `https://www.cursor.com/agents/mcp/oauth/callback` and `http://localhost:8787/callback`. If those are submitted together, vaultgate's rules reject the registration. That combination was not tested live here. If Connect fails before the consent page, read the vaultgate log. Do not weaken the redirect rules to force it through.

## Disconnect

**Disconnect** on `https://<domain>/account/agents` revokes that client's consent and tokens. Removing the plugin on the Grok Bot side does not tell vaultgate. Do both when access should end.

Confirm with the user before any create, edit, or delete, including enabling write, rotating the vault connection, or disconnecting a client.
