# Subdomain Settings

In `Subdomains` -> `Edit`, you can manage each subdomain in detail.

## A) General Routing

- Change upstream URL
- Enable `No TLS Verify` (for internal self-signed targets)
- Enable/disable HA
- Manage backend name + URL entries

## B) Auth Page (pre-access login page)

- Enable for sensitive services
- Dedicated credentials per subdomain
- Not the same as admin credentials

## C) GeoIP Access Policy

- `Off`
- `Allow List Countries`
- `Deny List Countries`

Examples:

- Allow only DACH: `allow` + `DE,AT,CH`
- Block specific countries: `deny` + country codes

Notes:

- Presets like `EU`, `DACH`, `North America` are available
- Local/private clients are treated as `LOCAL`

## D) Diagnostics

Badges show:

- DNS
- HTTP
- HTTPS
- TLS
- For HA: `Hosts Online x/x`
