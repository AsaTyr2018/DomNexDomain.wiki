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
- Monitor `proxy.waf.*` events for recurring scanner/flood sources

## 7) Treat GeoIP DB as runtime data

- MMDB files are local runtime assets, not source code.
- Do not commit `.mmdb` files to git.
- Keep the DB on the server at:
  - `/var/lib/domnexdomain/geoip/IP2LOCATION-LITE-DB1.MMDB`
- Official download source:
  - `https://download.ip2location.com/lite/`

## 8) Understand temporary edge auto-blocking

DomNexDomain includes a built-in WAF baseline for unknown-host flood mitigation.

- Blocks are temporary (15 minutes), not permanent.
- Temporary block events are auditable in LogCenter:
  - `proxy.waf.temp_block.set`
  - `proxy.waf.temp_block.hit`
- Do not overreact to a single temporary block event.
- Escalate only if the same source keeps reappearing after TTL expiration.

This model reduces noise and risk while avoiding accidental long-term lockouts.

## 9) Threat Intel policy model (allowlist-first)

Threat Intel has two explicit operation modes:

- `Monitor only`: collect and classify behavior (`XP/Level/Tier`) without automatic blocking.
- `Auto mode`: applies temporary soft blocks and escalates hard-risk sources to hard block.

Feed handling in this model:

- Feed opt-in is intelligence-first, not instant deny.
- A feed-listed IP is boosted into watch posture only when it actually hits your edge.
- First feed-only hit starts at watch Level 3 (`Watch boost`) instead of direct hard block.

Policy precedence:

1. allowlist override (always first)
2. policy mode behavior
3. enforcement/audit output

## 10) Hard-block behavior is edge-drop

Hard-blocked source IPs are dropped at app edge level.

- no rendered user-facing error body
- connection is closed quickly
- event remains auditable as `proxy.block.hard_drop`

Lifecycle note:

- Hard blocks are no longer infinite by default.
- After long inactivity, they transition to watch state and re-enter normal decay/rehabilitation.

This reduces scanner feedback and response surface while keeping operator traceability.

## 11) Use Smart Error trace IDs in incident response

Smart edge error pages expose a trace ID directly to the requester.

Use it as your primary correlation key:

1. Copy trace ID from error page.
2. Open LogCenter.
3. Search trace ID with broad filters (`All`) first.
4. Narrow by namespace/action/source for root cause.
