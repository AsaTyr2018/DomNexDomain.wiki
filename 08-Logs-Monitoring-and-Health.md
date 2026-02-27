# Logs, Monitoring, and Health

## Strategic Intel (LogCenter + MetricCenter)

`Strategic Intel` is the unified analytics workspace for events, telemetry, geo, investigations, and notifications planning.

Design goals:

- Full-width tabular visibility for high event volume
- Fast triage with operational filters
- Direct correlation from edge error page trace IDs to audit events
- Clear separation by purpose:
  - `Events` for log investigations
  - `Telemetry` for traffic and operational metrics
  - `Geo` for map-based analysis

`Events` table columns:

- timestamp
- severity level
- namespace
- action
- actor
- target
- source IP
- trace ID
- metadata

Dynamic filters:

- time window (`15m`, `1h`, `6h`, `24h`, `7d`, `all`)
- level (`critical`, `warn`, `info`)
- namespace
- action
- actor
- source IP
- source scope (`internal`/`external`)
- target contains
- free text (including trace/meta/path)

Typical event classes:

- auth events (`auth.login.*`, `auth.logout`, password reset events)
- security events (`proxy.waf.*`, IP block actions)
- proxy/edge events (`proxy.error.*`)
- control plane changes (`domain.*`, `host.*`, `settings.*`, `token.*`, `user.*`, `service.reload`)
- resilience/maintenance changes (`network.public_ip.changed.auto`, `maintenance.reachability.changed`, `maintenance.cloudflare.domain_updated`, `maintenance.cloudflare.update_failed`)

Threat Intel related classes:

- threat intelligence detection/actions (`threatintel.*`)
- hard-drop enforcement events (`proxy.block.hard_drop`)

## Smart Error Pages and Trace Correlation

When DomNexDomain serves an edge-side error page (for example disabled host, maintenance, geo block, unknown host, or origin unreachable), it includes a trace ID.

Operator workflow:

1. Copy trace ID from the error page.
2. Open `Logs` in the Web UI.
3. Keep action/actor/source filters on `All`.
4. Paste trace ID into the LogCenter search field.
5. Open matching `proxy.error.*` event and inspect source IP + metadata.

## WAF visibility in Strategic Intel Events

The edge WAF baseline writes explicit audit actions:

- `proxy.waf.temp_block.set`
- `proxy.waf.temp_block.hit`

Behavior summary:

- trigger: repeated unknown-host flood pattern from one source IP
- mitigation: temporary block for 15 minutes
- no permanent auto-block

Operational workflow:

1. Filter by namespace `proxy`.
2. Filter action by `proxy.waf.*`.
3. Check source IP and frequency.
4. Escalate to manual block only if repeated after TTL expiry.

## Threat Intel visibility (Strategic Intel + Threat Intel view)

Threat Intel is managed in the dedicated `Threat Intel` UI section.

Operational widgets:

- policy mode (`Monitor only` / `Auto mode`)
- feed sync health
- allowlist overrides
- blocked entries modal

Data views:

- `Events`: repeated IP detections with decision badges
- `Offenders`: burst offender consolidation by IP with XP/Level/Tier
- `Targets`: host/path fan-out per source IP

Decision labels are intentionally compact in the UI:

- `Monitor`
- `Soft set`
- `Soft active`
- `Hard set`
- `Hard active`
- `Watch boost`

Feed policy note:

- Feed matches are backend intelligence data by default.
- They do not create immediate hard blocks on sync.
- Enforcement starts when traffic is observed from that source.

## Health in the UI

- Dashboard with status gauges
- Domain/subdomain checks
- HA alerts only when backends are actually offline
- Traffic snapshot (24h): requests, unique visitors, traffic out, geo blocks
- Per-subdomain traffic gauges in subdomain settings
- Security widgets and operational controls consolidated in `Strategic Intel`

## DNS Maintenance and WAN-IP Resilience

DomNex includes an automatic resilience loop for WAN/provider instability:

- Public WAN IP sync every 10 minutes (plus immediate startup reconcile)
- DNS maintenance every 1 minute for apex and subdomains
- Cloudflare mismatch auto-reconcile (Apex, wildcard, and managed host FQDN records)

Event behavior is intentionally change-driven:

- status checks themselves are not emitted as periodic events
- only transitions/fixes/failures are written to the audit stream

## Strategic Intel Telemetry and Geo

The `Strategic Intel` menu provides request analytics focused on geography and distribution.

Filters:

- subdomain (`All Subdomains` or one host)
- time window (`1h`, `6h`, `24h`, `7d`)

Views:

- `Telemetry` tab:
  - top subdomains by request volume
  - KPI/alert strip
  - country/request quality analysis
- `Geo` tab:
  - embedded geo request map (no separate modal)
  - three map modes:
  - `Historical`: aggregated request distribution
  - `Live Trace`: real-time incoming request points with 10s TTL (active only while map is open in live mode)
  - `Threat Intel Map`: active threat-intel geography by risk state
    - green = monitor
    - yellow = soft block
    - red = hard block
- Country breakdown with request totals and status classes (`2xx`, `3xx`, `4xx`, `5xx`)
- `ZZ Breakdown` for unknown-country traffic per subdomain

## Prometheus

- Internal `/metrics` endpoint
- Example metrics:
  - request counters
  - failure counters
  - proxy request counters
  - geo block counters

## Traffic and visit statistics (persistent)

DomNexDomain stores traffic stats in SQLite using minute buckets.

Tracked data includes:

- requests
- bytes in / bytes out
- status classes (2xx, 3xx, 4xx, 5xx)
- geo-blocked requests
- unique visitors (IP-hash based)

This allows historical stats in the UI even after service restarts.

## Retention and purge operations

DomNexDomain includes retention controls in `Settings -> Advanced`.

- Retention values are configurable per data domain (audit, traffic, visitor hashes, threat intel, blocked IPs, login attempts, password reset tokens).
- A daily background job purges expired records.
- Purge actions are auditable via `retention.purge` in LogCenter.

See: [Data Retention and Privacy Baseline](./22-Data-Retention-and-Privacy-Baseline)
