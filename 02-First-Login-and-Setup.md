# First Login and Initial Setup

## Setup modes

DomNexDomain supports two first-access modes:

- Setup Assistant mode (recommended): OTS-unlocked, guided flow
- Classic bootstrap login mode: env-based bootstrap credentials

For new installations, use Setup Assistant mode.

## 1) Unlock setup with OTS

- Open admin endpoint.
- Enter the one-time setup code (OTS) shown in service output/log.
- Setup unlock is rate-limited and session-bound.

## 2) Choose setup path

- `Fresh setup`: new admin, baseline settings, first domain/subdomain path
- `Restore from backup`: upload backup archive, analyze, then apply restore setup

## 3) Create mandatory first admin

- Define the first admin account.
- Set strong password.
- Configure admin network policy after first login (per-user CIDR).

## 4) Baseline runtime settings

After initial setup/login, verify in `Settings`:

- `ACME Email`
- `ACME Staging` (testing only)
- `Public IPv4` (override manually for multi-WAN if needed)
- `Base Domain` (used for `admin.<domain>` endpoint strategy)
- NTP and retention policies

## 5) Domain onboarding

- Use Domain Wizard to register first domain
- For Cloudflare mode, let automation create/align baseline records
- Complete preflight and verification steps

## 6) Security hardening immediately after setup

- Add at least one additional admin account
- Configure `read-only` users for auditors/operators who must not mutate state
- Review `Access Control` for user, group, permission, and API token governance
- Review Threat Intel mode (`Monitor only` vs `Auto mode`)
- Configure external log forwarding if needed

## Related pages

- [Initial Setup Assistant and OTS](./23-Initial-Setup-Assistant-and-OTS)
- [Users and Roles](./06-Users-and-Roles)
- [Domain Wizard](./03-Domain-Wizard)
- [Security Best Practices](./09-Security-Best-Practices)
