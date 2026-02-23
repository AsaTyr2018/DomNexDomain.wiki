# Identity Providers (LDAP + OIDC)

DomNexDomain supports local-first external identity providers through:

- LDAP / Active Directory
- OIDC / OAuth2

SAML is intentionally not part of the current implementation scope.

## Where to configure

- `Settings -> Identity Providers`

## LDAP / Active Directory

Configuration fields:

- Enable LDAP
- LDAP URL (`ldaps://...` or `ldap://...` + StartTLS)
- Bind DN + Bind Password
- User Base DN + Group Base DN
- User Attribute (default `uid`)
- Role mapping groups:
  - Admin Group
  - Domain Admin Group
  - Read-Only Group
- Optional Domain IDs for `domain-admin`

Behavior:

- Successful LDAP login auto-provisions/updates a DomNex external shadow user (`auth_provider=ldap`).
- Group mapping decides DomNex role (`admin` / `domain-admin` / `read-only`).
- If `domain-admin` has no explicit domain IDs, DomNex assigns all domains.
- Login failures are externally generic (`login failed`) and internally audited with detail.
- LDAP availability/lock scenarios are handled without leaking authentication detail to clients.

Lifecycle sync:

- A 30-minute sync reconciles LDAP-backed users.
- If an LDAP user is removed upstream, the local LDAP shadow user is removed.
- If a DomNex LDAP-backed user is deleted, the user is queued for LDAP-side delete during sync.

## OIDC / OAuth2

Configuration fields:

- Enable OIDC
- Issuer URL
- Client ID + Client Secret
- Redirect URL (callback endpoint)
- Scopes
- Username Claim (default `preferred_username`)
- Groups Claim (default `groups`)
- Role mapping groups:
  - Admin Group
  - Domain Admin Group
  - Read-Only Group
- Optional Domain IDs for `domain-admin`

Behavior:

- Login page shows `Sign in with OIDC` when OIDC is enabled.
- OIDC callback validates state + nonce + ID token.
- Claims are mapped to username and groups.
- Group mapping decides DomNex role (`admin` / `domain-admin` / `read-only`).
- Successful OIDC login auto-provisions/updates a DomNex external user (`auth_provider=oidc`).

## Operational notes

- Keep at least one local break-glass admin account.
- Do not disable local admin access when introducing external IdP.
- Test group mappings with a low-privilege account first.
- Prefer strict TLS verification for LDAP and OIDC issuer endpoints.
