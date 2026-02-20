# Users and Roles

## Roles

Current Web UI user roles:

- `admin`: full access
- `domain-admin`: only assigned domains/subdomains

API token roles (for automation, not human user accounts):

- `admin`
- `operator`
- `read-only`

Current UI behavior:

- The user creation dropdown currently offers `admin` and `domain-admin`.
- `operator` and `read-only` are selected in API token management.

## Team recommendations

- Avoid day-to-day work with the main admin account
- Use one account per person
- Assign only required domains to domain-admin users

## UI features

- Create users
- Set domain assignments
- Reset passwords for other users (admin)
- Change your own password

## Best practice

- Use long unique passwords
- Disable or remove old accounts
