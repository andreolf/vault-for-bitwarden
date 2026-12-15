---
name: generate-and-save-password
description: Generate a password and save it to the vault only after the user explicitly confirms the item. Use when the user asks to create a login, store a new password, or replace a password on an existing item.
---

# Generate and save a password

Use the `vaultgate` server from this plugin. Generating needs `vault:generate`. Saving needs `vault:write`. Writing an explicit password also needs `vault:reveal`.

`vault:write` is off until the user sets `VAULTGATE_ENABLE_WRITE_SCOPE=true`, restarts vaultgate, disconnects the client, and connects again with the scope ticked. If the write tools are missing, say that and stop. Do not reveal a generated password as a substitute for saving it.

Never invent a password in the chat and ask them to store it. Never put a password in a shell command, a file, a URL, or a log. Confirm before every create, edit, move, or trash. A request to "make a password for this site" is not yet confirmation to write an item.

## Confirm, then store without showing it

Prefer this when they do not need to read the password.

1. Collect the item `name`, and for a login the `username` and `uris`. Use `list_folders` or `list_collections` only if they asked for a folder or a collection. Do not guess an organisation.
2. Ask for an explicit yes that restates the name, username, and URL, and says a password will be generated and stored. Do not include a password in that question.
3. After that yes, `create_item` with `type: login` or `secureNote`, the fields they confirmed, and `generate_password: true`. vaultgate stores a 24-character password and returns the item summary only, not the password.
4. Reply with the item name and id. Do not call `generate_password` on this path, and do not call `get_secret` afterwards.

`password` and `generate_password` together fail with `conflicting_arguments`. Without `collection_id` the item goes to the personal vault. A collection write also needs that organisation id in `VAULTGATE_WRITE_ORGANIZATIONS`, or the call fails with `policy_denied` and writes nothing.

## When they want to see it first

1. `generate_password` (`length` 8 to 128, default 24; `uppercase`, `lowercase`, `numbers`, `special` default true) or `generate_passphrase` (`words` 3 to 20, default 4). Nothing is stored.
2. Show the value once, and say it is now in the transcript. Generating does not save it.
3. Ask again, in a separate confirmation, before writing. Do not repeat the secret in that question.
4. After that yes, `create_item` with the explicit `password`. This needs `vault:write` and `vault:reveal`. The result summary still omits the password. Do not print it in the success message.

`create_item` cannot store a passphrase by itself. A passphrase they have seen has to be passed as `password` after the second confirmation.

## Replace a password

Confirm the item by name and username from `search_items` or `get_item`. After a separate yes, `update_item` with `item_id` and `generate_password: true`. The new password is stored and not returned. Use an explicit `password` only when they already have the value and have confirmed that exact change. That form also needs `vault:reveal`.

`trash_item` is a soft delete and still needs its own confirmation. There is no permanent-delete tool.
