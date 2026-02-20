# Security Best Practices

## 1) Restrict admin access

Use `DOMNEX_ADMIN_ALLOWED_CIDRS` strictly.

## 2) Expose only required ports

- External: usually only `80` and `443`
- Admin port: keep internal or tightly restricted

## 3) Passwords and tokens

- Use long random passwords
- Rotate tokens regularly
- Never share tokens in chats or screenshots

## 4) Least privilege

- Prefer domain-admin over global admin
- Use minimal token scopes

## 5) Secure internal upstreams

- Use internal TLS when possible
- Use `No TLS Verify` only when technically necessary

## 6) Watch audit signals

- Monitor failed logins
- Investigate unexpected configuration changes quickly

## 7) Treat GeoIP DB as runtime data

- MMDB files are local runtime assets, not source code.
- Do not commit `.mmdb` files to git.
- Keep the DB on the server at:
  - `/var/lib/domnexdomain/geoip/IP2LOCATION-LITE-DB1.MMDB`
- Official download source:
  - `https://download.ip2location.com/lite/`
