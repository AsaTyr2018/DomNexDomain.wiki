# Domain Wizard

## What it does

The wizard guides you through:

- Basic domain/provider setup
- Provider-specific DNS instructions
- Automatic preflight checks
- Reproducible DNS-to-ACME sequencing for reliable issuance

## Provider modes

- `Cloudflare`: API can provision DNS records automatically
- `Strato`: DNS is usually managed manually in provider portal
- `manual`: full DNS management by you

## Cloudflare wildcard certificate sequence

For Cloudflare-managed domains, DomNexDomain uses a fixed sequence:

1. Upsert `_acme-challenge` TXT record via Cloudflare API.
2. Wait 5 minutes for DNS propagation (fixed settle window).
3. Start Let's Encrypt DNS-01 validation and certificate request.

This delay is intentional to reduce false negatives caused by resolver/cache lag.

## Key checks

- `public_ipv4`
- `apex_dns_resolves`
- `apex_points_to_server`
- Additional Cloudflare API/zone checks

## Common issues

- Domain points to the wrong IP
- Missing router port forwarding
- Zone ID or token permissions are incorrect
- Validation started too early in external tools (DomNexDomain already waits 5 minutes by design for Cloudflare DNS-01)

## Deleting domains

- Use `Domains` -> `Delete`
- Remove active subdomains first when required
