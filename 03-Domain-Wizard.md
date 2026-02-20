# Domain Wizard

## What it does

The wizard guides you through:

- Basic domain/provider setup
- Provider-specific DNS instructions
- Automatic preflight checks

## Provider modes

- `Cloudflare`: API can provision DNS records automatically
- `Strato`: DNS is usually managed manually in provider portal
- `manual`: full DNS management by you

## Key checks

- `public_ipv4`
- `apex_dns_resolves`
- `apex_points_to_server`
- Additional Cloudflare API/zone checks

## Common issues

- Domain points to the wrong IP
- Missing router port forwarding
- Zone ID or token permissions are incorrect

## Deleting domains

- Use `Domains` -> `Delete`
- Remove active subdomains first when required
