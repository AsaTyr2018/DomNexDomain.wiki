# Product Roadmap

Compact overview of active and completed workstreams.

Validation status: reviewed and reconciled with current implementation on **March 17, 2026**.

## Planned

| Priority | Workstream | Scope |
|---|---|---|
| P4 | Alerting Channels | Webhook/Discord/E-Mail for HA, cert, auth, threat spikes |
| P5 | Certificate Center | Dedicated lifecycle page, expiry windows, renewal history |
| P6 | Deep Traffic Drilldown | Top paths, status trends, source hotspots, optional referrer insights |
| P7 | Domain Health Timeline | Historical DNS/HTTP/HTTPS/TLS/cert timeline |
| P8 | Security Hardening Profiles | Stronger session defaults, header profiles, optional admin/API mTLS |
| P9 | Advanced WAF / Threat Intel | Expanded signatures, behavior evolution, false-positive tuning |
| P11 | CGNAT / IPv6 Access Strategy | Clear operating modes for direct edge, relay guidance, IPv6-first visibility |
| P12 | TCP Direct Routing | Managed non-HTTP TCP listeners with policy/audit parity |
| P13 | External Log Streaming / SIEM (Phase 2) | Delivery umbrella for advanced SIEM integration (see P13a/P13b/P13c subtasks) |
| P13a | SIEM Collector Profiles | Collector-specific templates and payload mappings for Elastic, Loki, Splunk HEC |
| P13b | Redaction Policy Packs | Configurable outbound redaction/masking for sensitive fields before forwarding |
| P13c | Resilient Delivery Queue | Persistent queue/outbox with retry/backoff, health metrics, and failure visibility |
| P14 | Authorized External Integration Adapter Platform (incl. DomRoute) | Unified DomNex integration platform for allowlisted companion apps (`DomHA`, `DomRoute`, `DomHost`), including DomRoute adapter flow: secure pairing handshake, scoped app credentials, capability-driven UI contributions (schema-based), integration settings, sync/health visibility, and ownership-safe handoff for domain/cert/user boundaries |

## Considerations

- SAML federation is currently parked as a **consideration** and not part of the active local-first implementation scope.
- Current identity provider focus remains LDAP and OIDC/OAuth2.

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
| External Identity Providers (LDAP + OIDC/OAuth2) | LDAP and OIDC are implemented in `Settings -> Identity Providers`, including role/group mapping (`admin`/`domain-admin`/`read-only`), external-user provisioning, and local break-glass fallback |
| Smart Error Handling | Branded smart errors, trace IDs, HA/origin classification |
| Rate Limit + Auto-Block Baseline | Unknown-host flood detection, 15m temp block, WAF audit events |
| Threat Intel Foundation | Allowlist-first, 2-mode model, `New`/`Watched`/`Blocked` views, XP/Level/Tier, hard-block reconcile, edge hard-drop audit |
| Strategic Intel | Unified analytics workspace for events, telemetry, geo, trace investigations, and metrics consolidation |
| Trace Investigations | Dedicated trace timeline store, first-contact flow capture, chronological `flow`/`evidence`/`action` reconstruction, 60-day trace retention |
| UI Style System + Branding | Monolith/CyberMonolith/Custom profiles, consistent logo usage |
| SSH Bastion Baseline | Dedicated listener path, key-route model, audit visibility |
| Read-Only Role | Full observer mode, write/delete protections |
| External Log Streaming / SIEM (Phase 1) | Settings-based multi-target forwarding: Syslog (UDP/TCP), HTTP JSON, TCP JSON with per-target minimum level filtering |
| In-house 2FA (TOTP) | MFA module with TOTP verification, QR onboarding, recovery codes, per-role enforcement policy (`Settings -> MFA`), user self-service MFA controls (`My Account`), admin MFA reset, and break-glass CLI reset path |
| Backup/Restore in Web UI | Backup Center with manual encrypted export/import, scheduled local/FTP backups, archive browser, first-boot restore path in setup assistant, and post-restore check/warmup flow |
