# Domain-Assistent

## Was macht der Assistent?

Er fuehrt dich durch:

- Basisdaten (Domain, Provider)
- DNS-Hinweise je Provider
- Automatische Preflight-Pruefungen

## Provider-Varianten

- `Cloudflare`: API kann DNS-Eintraege automatisch setzen
- `Strato`: DNS meist manuell im Provider-Panel
- `manual`: komplette DNS-Pflege manuell

## Wichtige Checks

- `public_ipv4`
- `apex_dns_resolves`
- `apex_points_to_server`
- bei Cloudflare zusaetzlich API/Zone Checks

## Typische Fehler

- Domain zeigt auf falsche IP
- Router-Portweiterleitung fehlt
- Zone-ID/Token passt nicht

## Loeschen von Domains

- Geht ueber `Domains` -> `Delete`
- Vorher ggf. aktive Subdomains entfernen
