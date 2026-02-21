# Users and Roles

## Roles

Current Web UI user roles:

- `admin`: full access
- `domain-admin`: only assigned domains/subdomains
- `read-only`: view-only access (no write operations)

API token roles (for automation, not human user accounts):

- `admin`
- `operator`
- `read-only`

Current UI behavior:

- The user creation dropdown offers `admin`, `domain-admin`, and `read-only`.
- `operator` remains a token role for automation workflows.

## What read-only users can do

- Open all observer pages (Dashboard, MetricCenter, Domains, Subdomains, Logs)
- Use filters/search in LogCenter
- Open links and inspect diagnostics/status
- Logout

## What read-only users cannot do

- No create actions (domains, subdomains, users, tokens, routes)
- No update actions (settings, host policy, auth, geo, maintenance/disable)
- No delete actions (domains, subdomains, users, keys/routes)
- No reset/security write actions

Buttons for write actions are disabled in the UI, and server-side write endpoints remain access-controlled.

## Team recommendations

- Avoid day-to-day work with the main admin account
- Use one account per person
- Assign only required domains to domain-admin users
- Use `read-only` for audit/observer users who should never modify configuration

## UI features

- Create users
- Set domain assignments
- Reset passwords for other users (admin)
- Change your own password
- Read-only users are intentionally limited to view workflows

## Best practice

- Use long unique passwords
- Disable or remove old accounts
