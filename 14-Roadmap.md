# Product Roadmap

This page tracks the current planned workstreams for DomNexDomain.

## Priority 1: ~~Smart Error Handling for HA/Origin Failures~~ (Done)

### Why
Users currently may see generic browser errors when upstream/HA backends fail.

### Goal
Show a dedicated operator-grade error page (Cloudflare-style) with:
- trace/ray ID
- timestamp
- hostname
- error class
- direction hint: internal (origin/proxy) vs external (public DNS/TLS/reachability)

### Outcome
Done:
- DomNexDomain Smart Error Pages are active.
- Trace IDs are shown on error pages and correlated in Logs (`proxy.error.*`).
- HA all-backends-down now has a dedicated error classification and operator context.

## Priority 2: ~~Rate Limit + Auto-Block~~ (Baseline Done)

### Why
Bruteforce and request flooding still require mostly manual reaction.

### Goal
Per-host and global IP rate limiting with optional temporary auto-block.

### Outcome
Baseline delivered:
- built-in edge WAF flood detection for unknown-host abuse
- temporary auto-block with TTL (15 minutes)
- no permanent auto-ban by default
- explicit audit events for block set/hit (`proxy.waf.temp_block.*`)

Future expansion still planned:
- broader rule coverage
- configurable thresholds per host/domain
- richer signatures beyond unknown-host flood behavior

## Priority 3: Alerting

### Why
Critical events currently require manual checking.

### Goal
Notification channels (Webhook/Discord/Telegram/E-Mail) for:
- HA backend down
- certificate expiration/renewal failures
- repeated failed logins/bruteforce signals
- unusual unknown-country traffic spikes

### Outcome
Shorter mean-time-to-detect (MTTD).

## Priority 4: Certificate Center

### Why
Certificate information is visible but not yet centralized.

### Goal
Dedicated cert page with lifecycle status, expiry windows, latest renew attempts, and actionable errors.

### Outcome
Single-pane TLS operations.

## Priority 5: Traffic Drilldown

### Why
Current metrics are useful but root-cause analysis can be deeper.

### Goal
Per-subdomain traffic drilldown:
- top paths
- status-code distribution over time
- source-IP/UA hotspots

### Outcome
Faster anomaly diagnosis and capacity planning.

## Priority 6: Domain Health Timeline

### Why
Current health checks are mostly point-in-time.

### Goal
Timeline view for DNS/HTTP/HTTPS/TLS/Cert checks with historical trend.

### Outcome
Better visibility for intermittent failures.

## Priority 7: Security Hardening Pass

### Why
Core security exists, but profile-based hardening is still pending.

### Goal
Hardened policy presets:
- stricter session defaults
- security header profiles
- optional mTLS upstream mode

### Outcome
Consistent security baseline for production setups.

## Priority 8: WAF-Light Rule Engine (Advanced Expansion)

### Why
Baseline WAF exists, but advanced signature/rule coverage is still limited.

### Goal
Lightweight pattern-based filtering for common exploit probes (SQLi/XSS/path traversal/bad-bot signatures).

### Outcome
Early request rejection before origin load.

## Priority 9: Backup/Restore in Web UI

### Why
Backup and restore should be a guided operational workflow.

### Goal
In-app backup/export and restore/import with validation and safety checks.

### Outcome
Safer disaster recovery for non-technical operators.

## Priority 10: In-house 2FA (TOTP)

### Why
Password-only login is a single-factor risk for an internet-facing control plane.

### Goal
Add built-in TOTP 2FA without cloud dependency:
- Google Authenticator compatible
- Bitwarden and other TOTP apps compatible
- QR-code onboarding + manual setup key
- backup recovery codes
- policy mode (optional / required for admins)

### Outcome
Stronger account security with minimal operator overhead and no external 2FA service lock-in.

## Notes
- Priorities may change based on security incidents and operational feedback.
- GeoIP/MMDB integration and MetricCenter are already in active use and are considered foundational.
