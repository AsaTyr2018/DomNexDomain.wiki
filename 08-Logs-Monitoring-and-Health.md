# Logs, Monitoring, and Health

## Logs in the UI

The logs page includes:

- Failed login attempts
- Configuration changes
- Security-relevant actions
- Edge proxy error events (`proxy.error.*`) with trace IDs

Filters:

- by actor
- by action
- free-text search
- trace ID search (copy from Smart Error Page and paste into Logs search)

## Smart Error Pages and Trace Correlation

When DomNexDomain serves an edge-side error page (for example disabled host, maintenance, geo block, unknown host, or origin unreachable), it includes a trace ID.

Operator workflow:

1. Copy trace ID from the error page.
2. Open `Logs` in the Web UI.
3. Keep action/actor/source filters on `All`.
4. Paste trace ID into the search field.
5. Open matching `proxy.error.*` event and inspect source IP + metadata.

## Health in the UI

- Dashboard with status gauges
- Domain/subdomain checks
- HA alerts only when backends are actually offline
- Traffic snapshot (24h): requests, unique visitors, traffic out, geo blocks
- Per-subdomain traffic gauges in subdomain settings

## MetricCenter

The `MetricCenter` menu provides request analytics focused on geography and distribution.

Filters:

- subdomain (`All Subdomains` or one host)
- time window (`1h`, `6h`, `24h`, `7d`)

Views:

- Geo request map (country bubble map)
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
