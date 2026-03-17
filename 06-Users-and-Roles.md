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

- Open observer pages such as Dashboard, Strategic Intel, Domains, Subdomains, SSH Bastion, Threat Intel, Backup Center, and Settings
- Use filters/search in `Strategic Intel`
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

Manage these functions in `Access Control -> Users`.

- Create users
- Set domain assignments
- Reset passwords for other users (admin)
- Change your own password
- Per-user MFA enrollment in `My Account`
- Admin-side MFA reset for managed users
- Read-only users are intentionally limited to view workflows

## External identity providers

- LDAP and OIDC users are mapped to the same DomNex roles (`admin`, `domain-admin`, `read-only`).
- External users are provisioned/updated as managed external accounts after successful login.
- Detailed setup and mapping guidance: [Identity Providers (LDAP + OIDC)](./26-Identity-Providers-LDAP-and-OIDC)

## MFA and IP policy coupling

DomNexDomain enforces this rule server-side:

- `Disable IP check` is allowed only for users with active MFA enrollment.
- If MFA is reset/removed, `ip_check_disabled` is automatically forced back to `false`.

This prevents non-MFA accounts from bypassing source IP policy.

## MFA policy by role

Global policy is configurable in `Settings -> MFA`:

- require MFA for `admin`
- require MFA for `domain-admin`
- require MFA for `read-only`

When enabled for a role, login requires MFA and non-enrolled users cannot complete login.

## Best practice

- Use long unique passwords
- Disable or remove old accounts
