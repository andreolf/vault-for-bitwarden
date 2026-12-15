---
name: fill-login
description: Fill a vault login or TOTP code into a site during sign-in without echoing the secret. Use when the user asks to sign in, autofill a password, or enter a one-time code from their vault.
---

# Fill a login during sign-in

Use the `vaultgate` server from this plugin. Fetch only the field the page needs, type it into that field, and do not echo it. A revealed value still reaches the model and can sit in the transcript and in client logs. Do not also put it in the reply, a shell command, a file, a URL, or a log.

This is not permission to create, edit, move, or trash a vault item, or to change the account's password on the site. Stop and ask before any of those.

## Find the item

1. Take the site origin from the page they are on. `search_items` with `url` set to that origin and `type: login`.
2. If nothing matches, try `query` with the site name. If several match, ask which one using item name and username only.
3. Username and URIs are on the summary. `has_password` and `has_totp` say whether a secret exists. Do not call `get_secret` to discover that.
4. If the summary username is wrong for this page, stop and ask. Do not reveal other items to hunt.

## Type it

Use the browser or the sign-in form they already have open.

- Type `login.username` from the summary into the username field. That value is metadata.
- When the password field is ready, `get_secret` with `field: password` and type the returned `value` into the password field. The reply says that the password was entered, not what it is.
- When the page asks for a one-time code, `get_secret` with `field: totp`. Type `code`. If `seconds_remaining` is under 5, wait and fetch again instead of typing a code that is about to expire. Do not type or repeat the code. The TOTP seed is never returned; do not ask for it.
- Do not reveal `notes`, cards, identity fields, or hidden custom fields as part of sign-in.

One `get_secret` call is one field. Do not prefetch the password while still searching, and do not reveal both the password and the code unless the page asks for both.

If the form cannot be typed into, stop and say so. Do not fall back to printing the secret unless they explicitly ask to see that field. If they do, reveal that one field and do not repeat it later.

If sign-in fails, say that it failed. Do not reveal the password into the chat to "check" it. Ask before any second reveal. A wrong password is not a request to overwrite the vault item.
