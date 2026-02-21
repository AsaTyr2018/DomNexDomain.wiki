# Technical Reference

This section is intended for operators, architects, and security reviewers who want a deeper engineering view of DomNexDomain.

It summarizes the internal architecture and assurance model based on the current implementation state.

## 1) Architecture Overview

DomNexDomain runs as a single Linux process (statically linked Go binary) with modular internal components:

- Edge proxy engine (HTTP/HTTPS, WS, HA routing, maintenance/disable gates)
- ACME + DNS orchestration
- Control plane API + Web UI
- AuthN/AuthZ (RBAC + API scopes)
- Threat Intel + WAF baseline
- Metrics + audit/event pipeline
- SQLite persistence + encrypted secrets keystore

High-level request path:

1. Request arrives at edge listener (`:80` / `:443`)
2. Host route resolution
3. Security gates (blocked IP, WAF/threat policy, host state, geo policy, auth page if enabled)
4. Upstream selection (single upstream or HA backend policy)
5. Proxy forwarding and response accounting
6. Audit + metrics emission

## 2) Security and Threat Posture

Current design assumptions:

- Internet-facing edge is hostile by default.
- Unknown-host and scanner traffic is expected continuously.
- Privileged operations require authenticated and auditable control-plane actions.

Current controls include:

- RBAC (`admin`, `domain-admin`, `read-only`)
- API token scopes with domain boundaries
- Argon2id password hashing
- Session + CSRF protection
- Threat Intel (monitor/auto mode, allowlist-first)
- WAF temporary block behavior for scanner patterns
- Hard-block edge drop behavior
- Traceable smart error pages and LogCenter correlation

Residual risks remain (as with any edge product), especially around operator misconfiguration, broad network exposure, and external dependency trust.

## 3) Privilege Separation Model

- Process identity is expected to run under a dedicated service account (`domnexdomain`).
- Control-plane privileges are separated by role and token scope.
- Domain-scoped admins cannot perform global administrative actions.
- Read-only users can inspect but not mutate state.
- Secrets (for example Cloudflare/API bearer tokens) are stored encrypted in the application keystore.

## 4) Compliance and Governance Positioning

DomNexDomain is a technical control-plane product, not a compliance certificate.

It supports governance and auditability through:

- deterministic configuration workflows
- explicit role separation
- structured audit trails
- external log forwarding (`Settings -> Logservers`)

This enables operators to map implementation controls to their own regulatory and policy frameworks.

## 5) HA Concept (Current + WIP)

Current implementation:

- HA is optional and configured per subdomain.
- Supported modes: `failover`, `round_robin`.
- Health awareness and offline backend visibility are surfaced in UI.
- Error handling is traceable with branded edge responses.

WIP direction:

- deeper health semantics and failure classification
- richer balancing and policy controls
- tighter alerting integration for backend degradation events

## 6) DoS / Scanner Handling Summary

Observed edge behavior is currently mitigated by layered controls:

- unknown-host detection and throttling
- temporary auto-block behavior
- threat-intel driven escalation path
- auditable block decisions and trace correlation

Operationally, this is designed to reduce noise impact while preserving forensic visibility.

## 7) Related Internal Notes

This page is aligned with internal engineering notes under:

- `docs/intern/architecture-diagram.md`
- `docs/intern/threat-model.md`
- `docs/intern/hardening-matrix.md`
- `docs/intern/privilege-separation.md`
- `docs/intern/compliance-statement.md`
- `docs/intern/ha-concept.md`
- `docs/intern/dos-analysis.md`

Internal files are maintained as engineering artifacts; this wiki page is the public-facing technical reference.
