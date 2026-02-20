# Backup und Restore

## Was sichern?

- `/var/lib/domnexdomain/` (SQLite DB, Keys, ACME Cache)
- optional `/etc/domnexdomain/`

## Minimaler Backup-Plan

- taegliches Backup von `/var/lib/domnexdomain/`
- Aufbewahrung mindestens 7-14 Tage

## Restore (Grundprinzip)

1. Service stoppen
2. Backup zurueckspielen
3. Rechte pruefen (`domnexdomain` User)
4. Service starten
5. Login und wichtige Subdomains testen

## Wichtig

- Ohne Key-Datei sind verschluesselte Secrets nicht lesbar
- Backup von DB + Key immer gemeinsam betrachten
