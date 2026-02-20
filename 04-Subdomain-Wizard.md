# Subdomain Wizard

## Inputs

- Domain (dropdown from configured domains)
- Subdomain name (for example `music`)
- Upstream target (for example `http://192.168.1.50:8080`)

## With or without HA

- Non-HA: one target server
- HA: multiple backends + mode (`failover` or `round_robin`)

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
