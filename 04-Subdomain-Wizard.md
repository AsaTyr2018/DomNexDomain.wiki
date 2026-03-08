# Subdomain Wizard

## Inputs

- Domain (dropdown from configured domains)
- Subdomain name (for example `music`)
- Connection profile (`HTTP` default, optional `Streaming`)
- Upstream target (for example `http://192.168.1.50:8080`)
- Optional `SSH Bastion` checkbox (admin)

## With or without HA

- Non-HA: one target server
- HA: multiple backends + mode (`failover` or `round_robin`)
- SSH Bastion mode: no manual upstream field required in the wizard flow

## Connection profiles

- `HTTP` is the default profile when nothing is selected.
- `Streaming` applies a streaming-oriented proxy transport profile for that subdomain.
- Security policy layers (Threat Intel, WAF, geo policy, auth gates) remain active for both profiles.

If you need additional profiles, open a GitHub `Issue` / `Feature request`.

## Automatic checks

- Domain exists
- FQDN is available
- Upstream is reachable
- DNS/Cloudflare prerequisites are satisfied

`Create` is enabled only when required checks are green.

## Result

- DomNexDomain creates the route
- With Cloudflare, DNS can be provisioned automatically
- Certificate flow starts asynchronously
- If `SSH Bastion` is enabled, DomNexDomain also auto-creates an SSH Bastion route entry for that FQDN
