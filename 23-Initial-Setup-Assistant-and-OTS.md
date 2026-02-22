# Initial Setup Assistant and OTS

This page documents the first-boot setup path in detail.

## Why this exists

A fresh DomNexDomain instance does not have to rely on static bootstrap credentials.

First-time provisioning is protected by a one-time setup code (`OTS`) and an explicit setup flow in the Web UI.

## Setup states

DomNexDomain has two startup states:

- `Initialized`: normal login/API operation
- `Uninitialized`: setup assistant mode

When uninitialized:

- Regular control-plane API calls are blocked with `503` (`setup_required`)
- Only setup/style/csrf endpoints are available until setup is completed

## OTS (One-Time Setup) behavior

On first startup of an uninitialized instance, DomNexDomain:

- generates a one-time setup code
- writes it to disk: `/var/lib/domnexdomain/data/bootstrap/ots`
- logs the setup-required message including OTS hint to service logs

Security controls around OTS:

- setup unlock is rate-limited
- cooldown applies after repeated wrong attempts
- unlocked setup session has a TTL
- OTS is one-time and invalid after successful initialization

## First-boot operator flow

1. Open admin endpoint (for example `https://<host-or-admin-fqdn>:8443`)
2. Setup assistant appears (no dashboard behind login)
3. Enter OTS to unlock setup
4. Choose one path:
   - `Fresh setup`
   - `Restore from backup`
5. Complete mandatory admin creation
6. Complete initial baseline settings/domain choices
7. Apply setup
8. Instance switches to `Initialized`
9. Regular login becomes active

## Restore-from-backup path

Restore mode is available directly in first-boot setup.

Flow:

- Upload encrypted backup package (`.dnxbak`)
- Provide backup passphrase
- Analyze package metadata
- Continue to admin bootstrap step
- Apply restore-driven setup

Restore mode re-integrates DB state and keystore material so encrypted secrets remain decryptable after restore.

After restore apply, DomNexDomain also runs a post-restore check with certificate warmup attempts.

## Setup API endpoints

These endpoints are intentionally available pre-initialization:

- `GET /api/v1/setup/status`
- `POST /api/v1/setup/unlock`
- `POST /api/v1/setup/restore/upload`
- `POST /api/v1/setup/restore/analyze` (deprecated compatibility endpoint)
- `POST /api/v1/setup/apply`
- `GET /api/v1/style`
- `GET /api/v1/csrf`

All other `/api/v1/*` endpoints are gated until setup is completed.

## Operational notes

- If your instance is already initialized, setup assistant is hidden.
- If setup appears unexpectedly, verify data volume mounting and user table state.
- Keep service logs retained for bootstrap auditability.

## Related pages

- [Installation (Bare Metal)](./01-Installation-Bare-Metal)
- [First Login and Initial Setup](./02-First-Login-and-Setup)
- [Backup and Restore](./10-Backup-and-Restore)
- [Technical Reference](./20-Technical-Reference)
