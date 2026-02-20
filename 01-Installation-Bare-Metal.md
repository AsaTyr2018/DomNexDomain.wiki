# Installation (Bare Metal)

## Target Environment

- Linux (Debian/Ubuntu LTS recommended)
- `systemd`
- No Docker required for v1

## Default Paths

- Binary: `/usr/bin/domnexdomain`
- Config: `/etc/domnexdomain/`
- Database/state: `/var/lib/domnexdomain/`
- Logs: `/var/log/domnexdomain/`

## Basic Flow

1. Provide binary
2. Create required directories
3. Configure `.env`
4. Start `systemd` service

## Important `.env` variables

- `DOMNEX_BOOTSTRAP_USER`
- `DOMNEX_BOOTSTRAP_PASSWORD`
- `DOMNEX_HTTP_ADDR` (typically `:80`)
- `DOMNEX_HTTPS_ADDR` (typically `:443`)
- `DOMNEX_ADMIN_BIND` (for example `0.0.0.0:8443`)
- `DOMNEX_ADMIN_ALLOWED_CIDRS` (critical for security)

## Verify installation

- `systemctl status domnexdomain`
- Web UI is reachable
- Login works
