# Product Roadmap

Compact overview of active and completed workstreams.

## Planned

| Priority | Workstream | Scope |
|---|---|---|
| P2 | External Identity Providers (LDAP / OIDC / OAuth2) | Optional external auth, role/group mapping (`admin`/`domain-admin`/`read-only`), domain-scope mapping, local break-glass fallback |
| P3 | In-house 2FA (TOTP) | QR onboarding, recovery codes, admin-enforced policy |
| P4 | Alerting Channels | Webhook/Discord/E-Mail for HA, cert, auth, threat spikes |
| P5 | Certificate Center | Dedicated lifecycle page, expiry windows, renewal history |
| P6 | Deep Traffic Drilldown | Top paths, status trends, source hotspots, optional referrer insights |
| P7 | Domain Health Timeline | Historical DNS/HTTP/HTTPS/TLS/cert timeline |
| P8 | Security Hardening Profiles | Stronger session defaults, header profiles, optional admin/API mTLS |
| P9 | Advanced WAF / Threat Intel | Expanded signatures, behavior evolution, false-positive tuning |
| P10 | Backup/Restore in Web UI | Guided export/import with validation and safety checks |
| P11 | CGNAT / IPv6 Access Strategy | Clear operating modes for direct edge, relay guidance, IPv6-first visibility |
| P12 | TCP Direct Routing | Managed non-HTTP TCP listeners with policy/audit parity |
| P13 | External Log Streaming / SIEM (Phase 2) | Collector-specific profiles (Elastic/Loki/Splunk), redaction policy packs, resilient retry/backoff queues |
| P14 | DomRoute Integration Adapter | DomNex-side adapter for linking to a separate DomRoute deployment (integration settings, scoped API sync, health/status visibility, and ownership-safe handoff for domain/cert/user boundaries) |
| P15 | Authorized External Integration Framework | Generic DomNex integration host for allowlisted companion apps (`DomHA`, `DomRoute`, `DomHost`): secure pairing handshake, scoped app credentials, capability-driven UI contributions (schema-based), and strict ownership/permission guardrails |

## Separate Product Initiative: DomRoute

DomRoute is planned as a separate product (Project 2), not a DomNex roadmap item by itself.

DomRoute vision (high-level):
- A private, trust-based mesh network for friends, teams, and known peers.
- Secure communication and shared resources across distributed locations in an SD-WAN-inspired architecture.
- DomRoute is not an anonymity network. It is a controlled, identity-bound private infrastructure fabric.
- Designed for known peers, not unknown internet participants.
- Dual operating model:
  - standalone mode (autonomous operation)
  - DomNex integration mode (clear responsibility split)
- Invite-based onboarding and automated trust establishment
- Mesh-only DNS with distributed node synchronization
- Node-owned resource publishing with policy-controlled forwarding
- Strict public/private traffic-plane separation (fail-closed guardrails)
- Heartbeat-based topology map and mesh health visibility
- Controlled LAN gateway access with allowlisted DNS visibility

## Done

| Workstream | Delivered |
|---|---|
| Smart Error Handling | Branded smart errors, trace IDs, HA/origin classification |
| Rate Limit + Auto-Block Baseline | Unknown-host flood detection, 15m temp block, WAF audit events |
| Threat Intel Foundation | Allowlist-first, 2-mode model, Events/Offenders/Blocked views, XP/Level/Tier, hard-block reconcile, edge hard-drop audit |
| LogCenter + MetricCenter Split | Tabular investigation UX, dynamic filters, trace correlation, metrics consolidation |
| UI Style System + Branding | Monolith/CyberMonolith/Custom profiles, consistent logo usage |
| SSH Bastion Baseline | Dedicated listener path, key-route model, audit visibility |
| Read-Only Role | Full observer mode, write/delete protections |
| External Log Streaming / SIEM (Phase 1) | Settings-based multi-target forwarding: Syslog (UDP/TCP), HTTP JSON, TCP JSON with per-target minimum level filtering |
