# Installation (Bare Metal)

## Zielumgebung

- Linux (Debian/Ubuntu LTS empfohlen)
- `systemd`
- Keine Docker-Pflicht fuer v1

## Standard-Pfade

- Binary: `/usr/bin/domnexdomain`
- Konfiguration: `/etc/domnexdomain/`
- Datenbank/State: `/var/lib/domnexdomain/`
- Logs: `/var/log/domnexdomain/`

## Grundablauf

1. Binary bereitstellen
2. Verzeichnisse anlegen
3. `.env` konfigurieren
4. `systemd` Service starten

## Wichtige Variablen in der `.env`

- `DOMNEX_BOOTSTRAP_USER`
- `DOMNEX_BOOTSTRAP_PASSWORD`
- `DOMNEX_HTTP_ADDR` (typisch `:80`)
- `DOMNEX_HTTPS_ADDR` (typisch `:443`)
- `DOMNEX_ADMIN_BIND` (z. B. `0.0.0.0:8443`)
- `DOMNEX_ADMIN_ALLOWED_CIDRS` (sehr wichtig fuer Sicherheit)

## Nach der Installation pruefen

- `systemctl status domnexdomain`
- WebUI erreichbar
- Login funktioniert
