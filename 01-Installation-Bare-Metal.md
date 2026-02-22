# Installation (Bare Metal)

## Target Environment

- Linux (Debian/Ubuntu LTS recommended)
- `systemd`
- No Docker required for current release line

See [Prerequisites](./24-Prerequisites) for runtime vs build-time dependency details.

## Default Paths

- Binary: `/usr/bin/domnexdomain`
- Config: `/etc/domnexdomain/`
- Database/state: `/var/lib/domnexdomain/`
- Logs: `/var/log/domnexdomain/`

## Recommended install method

For easiest onboarding (including build dependencies), use:

- `deploy/systemd/setup-appliance.sh`

This helper installs required build tooling (Go + Node.js), builds DomNexDomain, then installs the service.

Advanced/manual path:

- `deploy/systemd/install-baremetal.sh`

Important: the script installs a prebuilt binary. It does not compile Go/Node sources.

Script responsibilities:

1. create service user and runtime directories
2. install binary and service unit
3. install environment template
4. enable/restart service
5. print first setup hint (including OTS log line when available)

## Important `.env` variables

- `DOMNEX_HTTP_ADDR` (typically `:80`)
- `DOMNEX_HTTPS_ADDR` (typically `:443`)
- `DOMNEX_ADMIN_BIND` (for example `0.0.0.0:8443`)
- `DOMNEX_ADMIN_ALLOWED_CIDRS` (optional fallback baseline; primary admin IP policy is configured per user in Web UI)
- `DOMNEX_BOOTSTRAP_PASSWORD` (optional)

### Bootstrap password behavior

- If `DOMNEX_BOOTSTRAP_PASSWORD` is set, classic bootstrap login mode can be used.
- If it is empty, DomNexDomain starts in setup-assistant mode (recommended).

## Verify installation

- `systemctl status domnexdomain`
- `journalctl -u domnexdomain -n 100 --no-pager`
- Admin endpoint is reachable
- For fresh install: setup assistant appears and can be unlocked with OTS

## GeoIP Database (Recommended)

DomNexDomain can use a local MMDB file for country detection (better stability than remote API-only lookups).

- Source: `https://download.ip2location.com/lite/`
- Package: `IP2LOCATION-LITE-DB1.MMDB.ZIP`
- Target directory: `/var/lib/domnexdomain/geoip/`
- Expected file path: `/var/lib/domnexdomain/geoip/IP2LOCATION-LITE-DB1.MMDB`

Example:

```bash
sudo mkdir -p /var/lib/domnexdomain/geoip
cd /tmp
curl -LO https://download.ip2location.com/lite/IP2LOCATION-LITE-DB1.MMDB.ZIP
sudo unzip -o IP2LOCATION-LITE-DB1.MMDB.ZIP -d /var/lib/domnexdomain/geoip
sudo chown -R domnexdomain:domnexdomain /var/lib/domnexdomain/geoip
sudo systemctl restart domnexdomain
```
