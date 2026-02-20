# Fehlerbehebung

## A) Login geht auf Admin-Domain nicht

Moeglich:

- `DOMNEX_ADMIN_ALLOWED_CIDRS` blockt Quell-IP
- DNS zeigt auf falsche IP
- Browser hat alte Cookies

## B) Domain-Preflight rot

Pruefen:

- richtige Public IPv4
- DNS-A/AAAA Eintraege
- Router-Portweiterleitung 80/443
- Cloudflare Token/Zone

## C) Subdomain erreichbar, aber Status gelb/rot

- DNS noch nicht ueberall propagiert
- Zertifikat noch in Ausstellung
- Upstream antwortet instabil

## D) Cloudflare Auto-Setup klappt nicht

- Token-Rechte pruefen
- Zone-ID pro Domain korrekt hinterlegen

## E) HA meldet Ausfall

- Backend URL/Port pruefen
- Dienst auf Zielserver pruefen
- TLS-Option passend setzen

## Hilfreiche Befehle

- `systemctl status domnexdomain`
- `journalctl -u domnexdomain -f`
