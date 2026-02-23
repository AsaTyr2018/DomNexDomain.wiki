# Threat Intel Operations

This page explains how to operate DomNexDomain Threat Intel in production.

## Core model

- Allowlist-first
- Two policy modes only
- XP/Level/Tier classification
- Consolidated offender/block views for high-volume traffic
- Cross-protocol signal path (HTTP/HTTPS edge + SSH bastion auth/forward denies)

## Policy modes

### 1) Monitor only

- Detects and records threat signals.
- Updates XP/Level/Tier state.
- Does not auto-block.
- Best for baselining and tuning.

### 2) Auto mode

- Detects and records threat signals.
- Applies temporary soft blocks at soft-risk levels.
- Escalates high-risk level to hard block.
- Hard-blocked sources are edge-dropped (`proxy.block.hard_drop`).
- Feed intelligence does **not** directly hard-block by itself.

## Enforcement behavior

Deterministic enforcement order on edge requests:

1. hard blocked IP list check
2. Threat Intel evaluation (signals -> XP/Level/Tier -> decision)
3. WAF temporary unknown-host check
4. route and policy gates

First terminal decision wins.

Soft block behavior:

- Temporary block window is applied by policy state.
- Soft block duration is an operator-controlled setting (`Soft Block Duration (minutes)` in Settings).
- Decision transitions in UI:
  - `Soft set`
  - `Soft active`

Hard block behavior:

- Source is placed in hard-block path.
- Requests are dropped at edge (connection close).
- Audit trail remains available for investigation.
- Hard blocks are operationally managed objects (visible in `Blocked` view) and can be reviewed/reversed by admins.
- Hard-block state is reused by SSH bastion source checks (`:2222`) so abusive IPs are denied before auth processing.
- Lifecycle transition: after 60 days of inactivity, a hard-blocked source is moved to `watch` state at Level 3 instead of staying permanently blocked forever.

## Operator tuning knobs (important)

Threat Intel behavior is intentionally tunable from Settings:

- Event threshold (`Event Threshold`)
- Offender threshold (`Offender Threshold`)
- Monitor/Soft/Hard level boundaries
- Soft block duration (`minutes`)

This allows adapting policy to traffic reality without changing code.

## Rehabilitation / Decay behavior

Current baseline decay is intentionally conservative:

- XP decay starts after idle periods and is applied in 30-minute steps.
- Level decay is slow (72-hour step-down cadence).
- Full automatic state cleanup requires sustained inactivity (>= 72h), zero XP/level, and no active block.
- While a source is actively soft-blocked or hard-blocked, decay is paused for that source.
- After hard-block watch transition, normal decay/rehabilitation resumes.

## Formal state model (operator view)

States:
- `monitoring`
- `watch`
- `softblock_active`
- `hardblock`
- `rehabilitated`

Key transitions:
- external feed-only hit -> `watch`
- level >= soft threshold in auto mode -> `softblock_active`
- level >= hard threshold in auto mode -> `hardblock`
- soft block expiry -> `monitoring|watch`
- hard-block idle-lifecycle downgrade -> `watch`
- sustained cooling (xp=0, level=0, idle window) -> `rehabilitated`

## Feed Opt-In behavior (false-positive safe)

- External threat feeds are stored as backend intelligence, not immediate enforcement.
- A feed-listed IP is only acted on when it actually sends traffic to your edge.
- On first real access with feed-only signal, the source enters `watch` with a Level 3 boost (`Watch boost`) rather than instant block.
- This keeps high-risk context while reducing false-positive permanent bans.

This keeps repeat offenders visible longer and reduces premature rehabilitation.

## SSH Bastion integration

Threat Intel is also fed by SSH bastion security events:

- `ssh.bastion.auth.denied`
- `ssh.bastion.forward.denied`

Behavior:

- Repeated SSH denies increase XP/Level for the source IP.
- Soft-block duration from Settings is applied to SSH source checks as well.
- Hard-blocked source IPs are denied on both HTTP/HTTPS edge and SSH bastion.

This gives one shared abuse state across web and SSH entry points.

## UI workflow

1. Open `Threat Intel`.
2. Verify policy mode and sync interval.
3. Review `Events` for repeated activity.
4. Review `Offenders` for burst behavior.
5. Open `Blocked` modal for consolidated blocked state.
6. Use `Allow` overrides only for verified false positives.

## Decision badges

Compact UI labels:

- `Monitor`
- `Soft set`
- `Soft active`
- `Hard set`
- `Hard active`
- `Watch boost`

## Recommended operating pattern

1. Start in `Monitor only` for baseline collection.
2. Build allowlist entries for known trusted scanners/agents.
3. Switch to `Auto mode`.
4. Review blocked/offender trends daily.
5. Keep manual hard blocks for confirmed abuse only.

## Troubleshooting notes

- For LAN/hairpin tests, some detections may be intentionally bypassed as internal traffic.
