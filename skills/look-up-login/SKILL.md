---
name: look-up-login
description: Look up a Bitwarden login from search and metadata, and reveal only the one field the user asked for. Use when the user asks which login matches a site, for a username, or for a single secret field.
---

# Look up a login

Use the `vaultgate` server from this plugin. The client may show it as `plugin-vault-for-bitwarden-vaultgate`. Call `vault_status` first if a tool returns `vault_unavailable`.

Search and metadata come from `vault:read`. A secret value comes only from `get_secret`, which needs `vault:reveal`. If that tool is absent, the consent does not include reveal. Ask the user to reconnect and tick `vault:reveal` for this one task. Do not try another tool to get the same value.

A value returned by `get_secret` is in the model context and can land in the transcript and in client logs. Say that once before the first reveal in a conversation. Then reveal only the single field they named, use it for the task, and do not repeat it in a later message, a shell command, a file, a URL, or a log.

## Metadata first

1. `search_items` with `query`, or with `url` when they named a site. Add `type: login` when they want a login. `limit` is 1 to 50. There is no paging; narrow the query when `truncated` is true.
2. An item summary includes `id`, `name`, `type`, and for a login `username`, `uris`, `has_password`, and `has_totp`. Hidden custom-field values are null. Usernames and URIs are metadata. Passwords, TOTP seeds, notes, and hidden fields are not.
3. If several items match, list name and username only and ask which one. Do not reveal anything to disambiguate.
4. `get_item` with that `item_id` when they need presence (`password`, `totp`, `notes`, each `{ "present": true | false }`) or the names in `hidden_fields`. Presence is not the secret.

Answer "do I have a password for this site?" from `has_password` or `get_item`. Do not call `get_secret` for that.

## One field

Call `get_secret` only after they ask for a value, with `item_id` and one `field`:

- `password`
- `totp` returns `{ "kind": "totp", "code", "seconds_remaining" }`. The seed is never returned.
- `notes`
- `card.number`, `card.code`
- `identity.<name>`, such as `identity.ssn`
- `sshKey.privateKey`
- `custom.<name>` for a hidden field listed in `hidden_fields`

One call returns one field of one item. Do not loop over fields. Do not reveal a password when they asked for the username. Do not reveal notes, cards, or identity data unless they asked for that field.

`not_found` means the item has no such field. `invalid_field` means the name was wrong. Say which field failed, without a value.

Looking something up is not permission to create, edit, move, or trash an item. Stop and ask before any of those.
