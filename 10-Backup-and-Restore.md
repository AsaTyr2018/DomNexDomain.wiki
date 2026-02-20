# Backup and Restore

## What to back up

- `/var/lib/domnexdomain/` (SQLite DB, keys, ACME cache)
- Optional: `/etc/domnexdomain/`

## Minimal backup plan

- Daily backup of `/var/lib/domnexdomain/`
- Keep at least 7-14 days retention

## Restore flow

1. Stop the service
2. Restore backup files
3. Verify file ownership (`domnexdomain` user)
4. Start the service
5. Validate login and critical subdomains

## Important

- Encrypted secrets require the key file
- Always treat DB and key file as a pair
