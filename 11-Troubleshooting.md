# Troubleshooting

## A) Login works on local admin port, but not on admin domain

Possible reasons:

- user-level `IP Access CIDRs` policy does not include your current source IP
- fallback `DOMNEX_ADMIN_ALLOWED_CIDRS` baseline does not include your source IP (when no per-user override exists)
- DNS points to wrong address
- Browser has stale cookies

## A.1) UI still shows old layout after update

If you recently upgraded and still see old pages (for example an older pre-Strategic-Intel layout):

1. Force reload (`Ctrl + F5`).
2. Retry in private/incognito window.
3. Verify the running binary includes latest embedded UI assets.

DomNexDomain serves embedded frontend assets from the Go binary, so stale browser cache is the most common reason for mismatch.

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
- for wildcard DNS-01, wait for the built-in 5-minute propagation window to complete

## D.1) Wildcard issuance feels "slow"

This is expected with Cloudflare DNS-01.

DomNexDomain intentionally performs:

1. TXT upsert (`_acme-challenge`) via API
2. Fixed 5-minute settle wait
3. Let's Encrypt validation and issuance

Use `journalctl -u domnexdomain -f` to watch progress in real time.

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
2. Open Web UI -> `Strategic Intel -> Investigations`.
3. Paste the trace ID into the pivot field.
4. Review the chronological flow/evidence/action timeline.

## H) Why does `All actions` mostly show proxy/WAF entries?

This usually means recent traffic volume is dominated by edge scanner noise.

Checks:

- Increase `Strategic Intel -> Events` time window (`24h`, `7d`, or `all`) to include broader history.
- Filter namespace to non-proxy domains (`auth`, `host`, `domain`, `settings`, `user`, `token`, `service`) to inspect control-plane actions.
- Verify audit API limit is not set too low in the running version.

## G) SSH Bastion login fails

If SSH bastion authentication or forwarding fails:

- verify the key fingerprint in client and DomNexDomain key list
- verify key is assigned to the correct route
- verify route target host/port
- verify client uses jump mode (ProxyJump/ProxyCommand), not direct bastion shell login
- verify Windows key file ACL is restricted

See full client examples and fixes:

- [SSH Bastion Client Guide](./16-SSH-Bastion-Client-Guide)
