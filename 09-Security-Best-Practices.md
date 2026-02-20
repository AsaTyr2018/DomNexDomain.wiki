# Sicherheits-Best-Practices

## 1) Admin-Zugriff einschränken

Nutze `DOMNEX_ADMIN_ALLOWED_CIDRS` strikt.

## 2) Nur noetige Ports

- Extern in der Regel nur `80` und `443`
- Admin-Port nur intern oder stark gefiltert

## 3) Passwoerter und Tokens

- Lange, zufaellige Passwoerter
- Tokens regelmaessig rotieren
- Niemals Tokens in Screenshots/Chats teilen

## 4) Least Privilege

- Domain-Admins statt globaler Admins
- API-Tokens nur mit minimalen Scopes

## 5) Interne Upstreams absichern

- Wenn moeglich internes TLS
- `No TLS Verify` nur wenn technisch notwendig

## 6) Audits ernst nehmen

- Login-Fehler beobachten
- Unerwartete Aenderungen sofort pruefen
