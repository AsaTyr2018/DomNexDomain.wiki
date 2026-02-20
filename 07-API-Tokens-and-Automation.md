# API-Tokens und Automation

## Wofuer?

Fuer Skripte, CI/CD oder externe Automatisierung.

## Token-Erstellung

In `API Management`:

- Name
- Rolle
- Rechte (global/domain/system read/write)
- Optionale Domain-Einschraenkung
- Ablaufzeit (TTL)

## Sicherheit

- Token wird nur einmal komplett angezeigt
- Danach sicher speichern (Passwort-Manager/Secret Store)
- Nur minimal noetige Rechte vergeben

## API-Dokumentation

- In der WebUI gibt es eine eigene `API Docs` Seite
- Dort sind Endpunkte mit Beispielen aufgefuehrt

## Basis-Prinzip

- Keine ungeschuetzte Write-API
- Bearer Token im Header:

`Authorization: Bearer <token>`
