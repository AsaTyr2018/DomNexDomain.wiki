# Subdomain-Einstellungen

In `Subdomains` -> `Edit` kannst du jede Subdomain einzeln verwalten.

## A) General Routing

- Upstream URL aendern
- `No TLS Verify` aktivieren (nur fuer self-signed interne Ziele)
- HA aktivieren/deaktivieren
- Backends mit Name + URL pflegen

## B) Auth Page (vorgelagerte Login-Seite)

- Aktivieren fuer sensible Dienste
- Eigene Zugangsdaten je Subdomain
- Nicht mit Admin-Login verwechseln

## C) GeoIP Access Policy

- `Off`
- `Allow List Countries`
- `Deny List Countries`

Beispiele:

- Nur DACH erlauben: `allow` + `DE,AT,CH`
- Bestimmte Laender sperren: `deny` + Codes

Hinweise:

- Presets wie `EU`, `DACH`, `North America` helfen beim Befuellen
- Lokal/private Clients werden als `LOCAL` behandelt

## D) Diagnostics

Badges zeigen direkt:

- DNS
- HTTP
- HTTPS
- TLS
- bei HA auch `Hosts Online x/x`
