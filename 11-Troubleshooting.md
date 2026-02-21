# Troubleshooting

## A) Login works on local admin port, but not on admin domain

Possible reasons:

- `DOMNEX_ADMIN_ALLOWED_CIDRS` blocks source IP
- DNS points to wrong address
- Browser has stale cookies

## B) Domain preflight is red

Check:

- correct public IPv4
- DNS A/AAAA records
- router forwarding for 80/443
- Cloudflare token/zone permissions

## C) Subdomain works, but status stays yellow/red

- DNS propagation still in progress
- certificate issuance still running
- upstream service is unstable

## D) Cloudflare auto-setup fails

- verify token scopes
- verify per-domain zone ID

## E) HA reports backend offline

- verify backend URL/port
- verify service status on target host
- verify TLS setting (`No TLS Verify`) matches backend cert setup

## Useful commands

- `systemctl status domnexdomain`
- `journalctl -u domnexdomain -f`

## F) How to investigate Smart Error Pages

If a user reports a DomNexDomain edge error page:

1. Copy the trace ID from the error page.
2. Open Web UI -> `Logs`.
3. Search for the trace ID with all filters on `All`.
4. Check the matching `proxy.error.*` event metadata (source IP, path, failure context).

## G) SSH Bastion login fails

If SSH bastion authentication or forwarding fails:

- verify the key fingerprint in client and DomNexDomain key list
- verify key is assigned to the correct route
- verify route target host/port
- verify client uses jump mode (ProxyJump/ProxyCommand), not direct bastion shell login
- verify Windows key file ACL is restricted

See full client examples and fixes:

- [SSH Bastion Client Guide](./16-SSH-Bastion-Client-Guide)
