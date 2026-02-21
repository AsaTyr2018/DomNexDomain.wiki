# Product Roadmap

This page tracks current and completed workstreams for DomNexDomain.

## Planned

## 1) External Log Streaming / SIEM Integration

### Why
Security operations require centralized event pipelines beyond the local UI.

### Goal
Export/security event delivery to external systems:
- Syslog (RFC5424, optional TLS)
- HTTP event sink
- Elastic/Loki/Splunk-friendly payload modes
- retry/backoff, batching, delivery visibility
- event scope controls + redaction policies

### Outcome
DomNexDomain can feed enterprise SOC/SIEM workflows directly.

## 2) In-house 2FA (TOTP)

### Why
Password-only login remains a single-factor risk.

### Goal
Built-in TOTP (no cloud dependency):
- authenticator app compatible
- QR onboarding + manual secret
- recovery codes
- admin-required policy option

### Outcome
Stronger control-plane account security.

## 3) Alerting and Notification Channels

### Why
Critical conditions still depend on manual checking.

### Goal
Notification routing for major events:
- HA backend down
- cert expiry/renewal failures
- repeated failed logins/bruteforce patterns
- threat-intel/WAF spikes

### Outcome
Lower mean-time-to-detect and faster response.

## 4) Certificate Center

### Why
Certificate visibility exists but is spread across views.

### Goal
Dedicated certificate lifecycle page:
- expiry windows
- renewal history and failures
- per-domain/subdomain status matrix

### Outcome
Single-pane TLS operations.

## 5) Deep Traffic Drilldown

### Why
Current metrics are solid but root-cause analysis can go deeper.

### Goal
Per-subdomain analytics expansion:
- top paths
- status over time
- source IP/UA hotspots
- optional referrer insights (for controlled public services)

### Outcome
Faster anomaly diagnosis and capacity planning.

## 6) Domain Health Timeline

### Why
Health checks are mostly point-in-time.

### Goal
Historical timeline for DNS/HTTP/HTTPS/TLS/certificate checks.

### Outcome
Better visibility for intermittent failures.

## 7) Security Hardening Profiles

### Why
Core controls exist, but profile-based hardening is still partial.

### Goal
Hardened policy presets:
- stricter session defaults
- optional admin/API mTLS mode
- stronger default security headers

### Outcome
Consistent production-grade hardening baseline.

## 8) Advanced WAF / Threat-Intel Expansion

### Why
Baseline auto-protection works, but rule depth can increase.

### Goal
Extended detection and policy controls:
- lightweight exploit-signature coverage (SQLi/XSS/path traversal/probe sets)
- behavior scoring evolution
- clearer false-positive tuning controls

### Outcome
Earlier request rejection and lower origin exposure.

## 9) Backup/Restore in Web UI

### Why
Backup/restore should be fully guided for operators.

### Goal
In-app export/import with validation and safety guardrails.

### Outcome
Safer recovery workflows for non-technical users.

## 10) CGNAT / IPv6 Access Strategy

### Why
Direct inbound access can break under CGNAT and mixed IPv4/IPv6 environments.

### Goal
Documented and productized access modes:
- direct public edge mode
- CGNAT-compatible relay strategy guidance
- IPv6-first operating model and visibility

### Outcome
Predictable external reachability across modern ISP setups.

## 11) TCP Direct Routing (Non-HTTP Services)

### Why
Users want controlled exposure of non-HTTP protocols with minimal open ports.

### Goal
Design and implement managed TCP routing model:
- explicit TCP listeners
- secure route mapping and policy controls
- logging/audit parity with HTTP stack

### Outcome
Broader protocol coverage without losing DomNexDomain governance.

## Done

## Smart Error Handling for HA/Origin Failures

Delivered:
- Branded Smart Error Pages with trace IDs
- clear failure-point context (`proxy.error.*`)
- HA all-backends-down classification with operator-friendly diagnostics

## Rate Limit + Auto-Block Baseline

Delivered:
- built-in unknown-host flood detection
- temporary auto-block (15 minutes)
- explicit WAF audit events (`proxy.waf.temp_block.*`)

## Threat Intel Management Foundation

Delivered:
- allowlist-first policy behavior
- two-mode model (`monitor_only`, `auto_mode`)
- Threat Intel Events/Offenders/Blocked workflows
- XP/Level/Tier state model and compact decision badges
- hard-block reconciliation for existing high-risk states
- hard-block app-level edge drop with audit (`proxy.block.hard_drop`)

## LogCenter + MetricCenter Separation

Delivered:
- tabular LogCenter for investigation workflows
- dynamic filters and trace correlation
- operational/security counters consolidated into MetricCenter

## UI Style System and Branding Baseline

Delivered:
- `Monolith`, `CyberMonolith`, `Custom` profiles
- consistent branding/logo across UI/login/error pages

## SSH Bastion Baseline

Delivered:
- dedicated SSH bastion listener path
- key-based route model with UI integration
- audit visibility for bastion operations

## Read-Only Role

Delivered:
- observer-only access mode in UI
- non-destructive filtering/investigation workflow
- write/delete actions blocked in read-only context
