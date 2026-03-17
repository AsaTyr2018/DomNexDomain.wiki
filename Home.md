# DomNexDomain User Guide

Welcome to the DomNexDomain wiki.

This guide is intentionally written for non-technical users and operators who want clear, practical steps.

## Recommended Start

1. [Quick Start (10 Minutes)](./00-Quick-Start)
2. [Prerequisites](./24-Prerequisites)
3. [Installation (Bare Metal)](./01-Installation-Bare-Metal)
4. [First Login & Initial Setup](./02-First-Login-and-Setup)
5. [Initial Setup Assistant and OTS](./23-Initial-Setup-Assistant-and-OTS)

## Topics

- [Domain Wizard](./03-Domain-Wizard)
- [Subdomain Wizard](./04-Subdomain-Wizard)
- [SSH Bastion Client Guide](./16-SSH-Bastion-Client-Guide)
- [Subdomain Settings (HA, Auth Page, GeoIP, Maintenance/Disable)](./05-Subdomain-Settings)
- [Dashboard Widget Guide](./25-Dashboard-Widget-Guide)
- [UI Style Profiles and Branding](./17-UI-Style-Profiles-and-Branding)
- Access Control in the Web UI now consolidates:
  - users
  - groups
  - permission matrix
  - API tokens
- [Users and Roles](./06-Users-and-Roles)
- [Identity Providers (LDAP + OIDC)](./26-Identity-Providers-LDAP-and-OIDC)
- [API Tokens and Automation](./07-API-Tokens-and-Automation)
- [Threat Intel Operations](./18-Threat-Intel-Operations)
- [Logservers and External SIEM](./19-Logservers-and-External-SIEM)
- [Operating Profiles (Quickstart Gate / Warden Gate)](./21-Operating-Profiles)
- [API Usage Guide](./13-API-Usage-Guide)
- [Product Roadmap](./14-Roadmap)
- [Technical Reference](./20-Technical-Reference)
- [Logs, Monitoring, and Health](./08-Logs-Monitoring-and-Health)
- [Data Retention and Privacy Baseline](./22-Data-Retention-and-Privacy-Baseline)
- [Security Best Practices](./09-Security-Best-Practices)
- [Backup and Restore](./10-Backup-and-Restore)
- [Troubleshooting](./11-Troubleshooting)
- [Glossary](./12-Glossary)
- [Support](./15-Support)

## Who is DomNexDomain for?

- Home lab users
- Small teams with multiple internal services
- Operators who want one Linux service instead of a stack of separate tools

## What Changed Recently

- New first-boot Setup Assistant with OTS unlock and setup API gating
- In-house MFA/2FA upgrades:
  - per-role MFA enforcement in `Settings -> MFA` (`admin`, `domain-admin`, `read-only`)
  - per-user MFA self-service in `My Account`
  - admin MFA reset with break-glass operational path
  - security coupling: `Disable IP check` is only allowed for MFA-enabled users
- `Audit Stream` has evolved into `LogCenter`:
  - full-width tabular log view
  - dynamic filters for high-volume investigations
  - trace-ID and source-IP oriented troubleshooting flow
- `LogCenter` + `MetricCenter` are now merged into `Strategic Intel`:
  - `Overview`, `Events`, `Telemetry`, `Geo`, `Investigations`, `Notifications`
  - cleaner navigation for big-data operations
  - geo map embedded directly in the `Geo` tab
  - `Investigations` now pivots directly on trace IDs and shows chronological `flow`, `evidence`, and `action` entries
- Resilience upgrades after internet/provider drops:
  - Public WAN IP sync now runs every 10 minutes and performs startup reconcile
  - DNS maintenance worker runs every 1 minute for apex + subdomain reachability transitions
  - automatic Cloudflare domain/host reconciliation on mismatch
  - maintenance writes change events only (no periodic check spam)
- Built-in edge WAF baseline:
  - automatic temporary block on unknown-host flood patterns
  - 15-minute TTL (no permanent auto-block)
- Threat Intel management upgrades:
  - two policy modes: `Monitor only` and `Auto mode`
  - allowlist-first behavior across both modes
  - XP/Level/Tier model with `New`, `Watched`, and `Blocked` views
  - feed intelligence is backend-first (no direct hard block on feed sync)
  - first real feed-only access enters `Watch boost` (Level 3) instead of instant block
  - hard blocks age into watch state after long inactivity for controlled lifecycle
  - hard-block requests are edge-dropped (`proxy.block.hard_drop`) instead of rendered as normal error pages
- Trace collection upgrades:
  - dedicated trace timeline store for reproducible investigations
  - first-contact flow capture at the edge
  - trace retention limited to `60 days` with automatic pruning
- Retention controls in `Settings -> Advanced`:
  - configurable data retention per data domain
  - automatic daily purge job
  - audit evidence via `retention.purge` actions in LogCenter
- Smart error pages:
  - branded DomNexDomain pages for routing/policy/origin failures
  - embedded trace IDs for direct log correlation
- Style system and branding:
  - `Monolith`, `CyberMonolith`, and `Custom` themes
  - logo integrated across navigation, login, and error pages
- Dedicated `Backup` menu with encrypted packages, scheduler, FTP target, and post-restore check/cert warmup
- GeoIP data pipeline upgrades:
  - multi-source ingest (`.mmdb`, `.csv`, `.mmdb.gz`, `.csv.gz`, `.zip`)
  - compiled Source-of-Truth MMDB for runtime lookups
  - auto-compile on upload/start + scheduled compile checks
  - `Settings -> GeoIP Sources` now includes source index, dataset stats, and upload progress

## Important

- Restrict admin access to trusted networks only.
- Complete first-boot setup immediately after installation and store admin credentials securely.
- Use `HTTPS` for all external access whenever possible.

## Need Help?

- GitHub issues: use the repository issue tracker for bugs and feature requests.
- Discord: https://discord.gg/GnAUmXhfeG
