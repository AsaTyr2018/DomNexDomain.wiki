# Data Retention and Privacy Baseline

DomNexDomain provides configurable retention controls in `Settings -> Advanced`.

The retention worker runs automatically (daily) and purges old operational/security data from SQLite.

## Why this matters

- Keeps security telemetry useful while limiting long-term personal data storage
- Reduces legal/privacy risk for internet-exposed homelab and small-team deployments
- Prevents unbounded growth of logs/metrics/threat data
- IP addresses are treated as operational security data and are subject to retention limits.

## Default policy (Balanced baseline)

- Audit events: `90` days
- Traffic buckets: `30` days
- Visitor hashes: `30` days
- Threat intel matches/state: `60` days
- Blocked source lifecycle review window: `60` days
- Trace timeline entries: `60` days
- Login attempts: `30` days
- Password reset tokens: `7` days

## What is purged

- `audit_events`
- `host_traffic_minute`
- `host_traffic_class_minute`
- `host_visitors_daily`
- `threat_intel_matches`
- `threat_intel_ip_state` (non-permanent and no active ban)
- `trace_events`
- `login_attempts`
- `password_reset_tokens`

`blocked_ips` is not blindly purged as a detached table anymore. Active blocked-source lifecycle is handled by Threat Intel rehabilitation/decay logic and the configured blocked-days policy.

## Operator guidance

1. Start with defaults and monitor incident response quality for 1-2 weeks.
2. Increase retention only where justified by your operational/security process.
3. Keep retention aligned with your backup policy.
4. Review values quarterly (or after major exposure changes).

## Verification

- `retention.purge` events are written to `Strategic Intel -> Events` when records are removed.
- Settings are persisted in runtime config and survive service restarts.

## Legal responsibility

DomNexDomain does not automatically ensure legal compliance. Operators remain responsible for lawful use.

## Suggested profile presets

- Privacy strict: 30d audit, 14d traffic/visitor, 30d threat
- Balanced (default): 90d audit, 30d traffic/visitor, 60d threat
- Forensic: 180d audit, 90d traffic/visitor, 90d threat
