# Operating Profiles

DomNexDomain provides two official operating profiles to make rollout predictable for both small setups and hardened environments.

The intent is not to reduce security ambition. It is a deployment ramp.

## 1) Quickstart Gate (Default)

Use this profile for first deployment and small operator teams.

Baseline posture:

- HTTPS/TLS enabled
- Admin access policy via per-user CIDR controls (with optional runtime fallback baseline)
- Baseline threat protections enabled
- Single upstream routing per subdomain
- Strategic Intel enabled for investigation

Best for:

- first production rollout
- low complexity service maps
- fast validation of connectivity + certificate flow

## 2) Warden Gate (Hardening)

Use this profile for higher exposure, higher risk appetite control, or stricter governance.

Hardened posture:

- Threat Intel in `Auto mode`
- Geo policy enabled per sensitive subdomain
- HA routing where service continuity is required
- External SIEM forwarding (`Settings -> Logservers`)
- Stricter admin/API governance (and roadmap path for optional mTLS / 2FA)

Best for:

- internet-exposed production services
- audit-heavy operations
- security-first edge posture

## Migration Path

Recommended adoption sequence:

1. Start in `Quickstart Gate`.
2. Validate stability (TLS, DNS, host routing, logs).
3. Move high-value hosts to `Warden Gate` controls.
4. Expand hardening coverage iteratively.

## Related Pages

- [Security Best Practices](./09-Security-Best-Practices)
- [Threat Intel Operations](./18-Threat-Intel-Operations)
- [Logservers and External SIEM](./19-Logservers-and-External-SIEM)
- [Technical Reference](./20-Technical-Reference)
- [Product Roadmap](./14-Roadmap)
