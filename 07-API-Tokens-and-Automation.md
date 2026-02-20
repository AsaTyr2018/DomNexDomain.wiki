# API Tokens and Automation

## Purpose

Use API tokens for scripts, CI/CD, and external automation.

## Token creation

In `API Management`:

- Name
- Role
- Permissions (global/domain/system read/write)
- Optional domain scope
- Expiration (TTL)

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
