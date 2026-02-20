# Logs, Monitoring, and Health

## Logs in the UI

The logs page includes:

- Failed login attempts
- Configuration changes
- Security-relevant actions

Filters:

- by actor
- by action
- free-text search

## Health in the UI

- Dashboard with status gauges
- Domain/subdomain checks
- HA alerts only when backends are actually offline

## Prometheus

- Internal `/metrics` endpoint
- Example metrics:
  - request counters
  - failure counters
  - proxy request counters
  - geo block counters
