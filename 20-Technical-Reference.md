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

Connection handling flow:

```mermaid
flowchart LR
  C[Client] --> E[DomNex Edge :80/:443]
  E --> R{Known Host?}
  R -- No --> U[Unknown-host handling<br/>smart error + audit]
  R -- Yes --> G{Security Gates}
  G -->|blocked/threat/geo/state/auth fail| X[Policy/Error response<br/>+ trace ID + audit]
  G -->|pass| H{Routing Mode}
  H -->|single| S[Single upstream]
  H -->|HA failover/round_robin| B[Backend selector]
  S --> O[Origin service]
  B --> O
  O --> E
  E --> C
  E --> M[(Metrics)]
  E --> A[(Audit / Strategic Intel / external log targets)]
```

## 1.3) Deterministic Decision Chain (Assurance Statement)

For one incoming request, DomNex evaluates controls in a deterministic, short-circuit order:

1. blocked IP check
2. Threat Intel decision
3. WAF temporary block check
4. route/host-state/geo/auth/HA gates
5. upstream forwarding

If any step returns a terminal result (drop/deny/error), subsequent steps are not evaluated for that request.

## 1.2) Initialization Gate (First-Boot Security)

DomNexDomain now supports an explicit uninitialized state for fresh installations.

When uninitialized:

- normal control-plane API routes are blocked with `setup_required`
- only setup bootstrap endpoints are available
- setup unlock requires a one-time setup code (OTS)

This prevents accidental or opportunistic control-plane takeover before owner-led initialization is completed.

## 1.1) Bypass Prevention (Assurance Statement)

DomNexDomain is designed to act as the gatekeeper in front of origin services.

- Origin services should accept traffic only from trusted DomNex-side network paths.
- Direct public origin exposure should be avoided.
- Firewall/ACL policy should enforce that edge policy is not bypassed.

This preserves the intended security boundary where routing, policy, and audit controls are applied.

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
- Traceable smart error pages and Strategic Intel correlation

Residual risks remain (as with any edge product), especially around operator misconfiguration, broad network exposure, and external dependency trust.

### 2.1) Formal Threat Escalation State Machine

States:
- `monitoring`
- `watch`
- `softblock_active`
- `hardblock`
- `rehabilitated` (cleanup terminal state in active TI tables)

Transitions:
- `monitoring -> watch`: known threat boost signal (`signature.*` or external feed match)
- `monitoring|watch -> softblock_active`: `mode=auto_mode` and `level >= softMinLevel`
- `monitoring|watch|softblock_active -> hardblock`: `mode=auto_mode` and `level >= hardLevel` (or hard promotion)
- `softblock_active -> monitoring|watch`: soft block expires (`ban_until <= now`)
- `hardblock -> watch`: long-idle lifecycle downgrade window reached
- `monitoring|watch -> rehabilitated`: zero XP/level + idle cleanup window + no active block + not allowlisted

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

IP addresses are treated as operational security data and are subject to retention limits.

DomNexDomain does not automatically ensure legal compliance. Operators remain responsible for lawful use.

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

## 6.1) Logging Scope Boundary

In scope:
- security and control-plane events (auth outcomes, policy denials, threat actions, SSH bastion auth/forward actions, route errors)
- trace IDs for cross-correlation in `Strategic Intel`

Out of scope:
- full payload/body content logging
- secret material logging (passwords, private keys, token plaintext)

Operational note:
- local/LAN-origin traffic is intentionally excluded from persisted traffic statistics to reduce distortion.

## 6.2) Geo Decision Precision

Country derivation precedence:
1. trusted country header (only from configured trusted proxies)
2. local GeoIP resolver fallback

Policy semantics:
- `allow`: deny if country is not in configured set
- `deny`: deny if country is in configured set
- `LOCAL` scope is exempt from geo blocking

Accuracy depends on both dataset quality and trusted-proxy boundary correctness.

## 7) Source and Scope

This page is the public-facing technical summary and is maintained to reflect the current released implementation state.
