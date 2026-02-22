# Backup and Restore

## Integrated backup package (recommended)

DomNexDomain provides an integrated encrypted backup format:

- Format: `.dnxbak`
- Encryption: passphrase-protected package encryption
- Integrity: embedded SHA-256 checks for DB and keystore payloads

## What is included

- Users and roles
- Domains and subdomains
- Runtime settings
- Encrypted secrets state from database
- Keystore material (`keystore.key`) required to decrypt stored secrets

## What is intentionally excluded

- LE/ACME certificate cache directory

Reason: ACME cert cache can expire and should be reacquired cleanly when needed.

## Backup menu (Web UI)

Use the dedicated `Backup` navigation menu.

It contains:

- Manual backup create/download
- Backup analyze/preview
- In-place restore
- Scheduled backup controls
- FTP target configuration for scheduled uploads

## Create backup (Web UI)

1. Open `Backup`
2. Enter backup passphrase (minimum 12 chars)
3. Click `Create & Download Backup`
4. Store package securely

## Analyze/verify backup (Web UI)

1. In `Backup`, select package file
2. Enter backup passphrase
3. Click `Analyze Package`
4. Verify metadata (creation time, users/domains/subdomains, checksums)

## Restore options

### A) First-boot restore via Setup Assistant (preferred)

1. Start fresh node
2. Open setup assistant
3. Unlock with OTS
4. Select `Restore from Backup`
5. Upload `.dnxbak` + passphrase
6. Verify package metadata
7. Continue setup and apply

### B) In-place restore on running node (admin only)

1. Open `Backup`
2. Upload `.dnxbak` and passphrase
3. Type `RESTORE` confirmation
4. Apply restore
5. Review post-restore check result
6. Trigger service reload

## Post-restore check and certificate warmup

After restore, DomNexDomain runs a post-restore health check.

Included checks:

- Domain live-check summary
- Host DNS/HTTPS/TLS/cert validity counters
- Certificate warmup attempts (`HTTPS` probe with SNI per host)
- Structured issue list for unresolved hosts

If LE certs were not already cached, cert warmup helps trigger immediate certificate retrieval on active routes.

A manual check is also available in `Backup` (`Run Post-Restore Check`).

## Scheduled backup + FTP upload

You can enable periodic encrypted backups in `Backup`:

- Scheduler enable/disable
- Interval in hours
- Stored backup passphrase (masked)
- Optional FTP upload target:
  - host/port/user/password
  - remote directory
  - TLS mode (`off`, `explicit`, `implicit`)

If FTP is enabled, each scheduled `.dnxbak` is uploaded automatically.

## Operational security notes

- Backup passphrase is never returned in plaintext by APIs/UI.
- Keep `.dnxbak` files and passphrase separate.
- Treat backup artifacts as high-sensitivity operational security data.
- After restore, re-validate admin access and critical routes.
