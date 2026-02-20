# First Login and Initial Setup

## 1) Bootstrap login

- Log in with `DOMNEX_BOOTSTRAP_USER` and `DOMNEX_BOOTSTRAP_PASSWORD`.

## 2) Immediate actions

- Change the admin password
- Create at least one additional admin account
- Store credentials in a password manager

## 3) Check runtime settings

In `Settings`:

- `ACME Email`
- `ACME Staging` (testing only)
- `Public IPv4` (override manually for multi-WAN if needed)
- `Base Domain` (used for `admin.<domain>`)

## 4) Optional: Cloudflare token

- Add the token in `Settings` if you use Cloudflare automation

## 5) Reload service

- Use the reload button in the UI when needed
