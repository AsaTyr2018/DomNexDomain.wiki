# API Tokens and Automation

## Purpose

Use API tokens for scripts, CI/CD, and external automation.

## Token creation

In `Access Control -> API Tokens`:

- Name
- Role (`admin`, `operator`, `read-only`)
- Permissions (global/domain/system read/write)
- Optional domain scope
- Expiration (TTL)
- Token inventory with revoke controls
- Last-used visibility for operational review

Note:

- `operator` is a token role for automation.
- `read-only` can be used for both tokens and Web UI observer users.
- Web UI user roles are `admin`, `domain-admin`, `read-only`.

## Security

- Token value is shown only once at creation time
- Store it securely (password manager or secret vault)
- Grant only minimal required permissions

## API documentation

- Built-in `API Docs` page in the Web UI
- Includes endpoint examples

## Basic rule

- No unauthenticated write API
- Use Bearer auth header:

`Authorization: Bearer <token>`

## Full request examples

For complete endpoint examples (copy/paste curl commands), see:

- [API Usage Guide](./13-API-Usage-Guide)
