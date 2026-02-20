# Subdomain-Assistent

## Eingaben

- Domain (Dropdown aus vorhandenen Domains)
- Subdomain-Name (z. B. `music`)
- Ziel (Upstream), z. B. `http://192.168.1.50:8080`

## Mit oder ohne HA

- Ohne HA: ein Zielserver
- Mit HA: mehrere Backends + Modus (`failover` oder `round_robin`)

## Auto-Checks (kein manueller Knopf noetig)

- Domain vorhanden
- FQDN noch frei
- Upstream erreichbar
- DNS/Cloudflare Voraussetzungen

Nur bei gruenen Checks wird `Create` aktiv.

## Ergebnis

- DomNexDomain legt Route an
- Bei Cloudflare kann DNS automatisch gesetzt werden
- Zertifikatsprozess startet asynchron
