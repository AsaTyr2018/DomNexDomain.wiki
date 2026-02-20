# Logs, Monitoring und Health

## Logs in der UI

Die Log-Seite zeigt:

- Login-Fehler
- Konfigurationsaenderungen
- Sicherheitsrelevante Aktionen

Filter:

- nach Actor
- nach Action
- freie Suche

## Health in der UI

- Dashboard mit Status/Gauges
- Domain/Subdomain-Checks
- HA-Warnungen nur bei echten Ausfaellen

## Prometheus

- `/metrics` Endpoint intern verfuegbar
- Beispiele:
  - Request-Counter
  - Fehler-Counter
  - Proxy-Requests
  - Geo-Blocks
