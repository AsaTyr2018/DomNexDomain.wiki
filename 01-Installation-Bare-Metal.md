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
- `DOMNEX_ADMIN_ALLOWED_CIDRS` (optional fallback baseline; primary admin IP policy is configured per user in Web UI)

## Verify installation

- `systemctl status domnexdomain`
- Web UI is reachable
- Login works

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
