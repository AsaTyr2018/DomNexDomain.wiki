# Schnellstart (10 Minuten)

## Ziel

Du willst schnell eine Domain und eine Subdomain online bringen.

## Voraussetzungen

- DomNexDomain laeuft bereits als Service
- Ports `80` und `443` sind auf deinen Server weitergeleitet
- Du kannst die WebUI erreichen

## Schritt 1: Einloggen

- Oeffne die Admin-Oberflaeche
- Logge dich mit deinem Admin-Konto ein

## Schritt 2: Domain anlegen

- Gehe zu `Domains`
- Starte den Domain-Wizard
- Waehle deinen Provider (`Cloudflare`, `Strato`, `manual`)
- Folge den DNS-Hinweisen

## Schritt 3: Subdomain anlegen

- Gehe zu `Subdomains`
- Waehle eine bereits angelegte Domain
- Trage Subdomain-Name ein (z. B. `app`)
- Trage internes Ziel ein (z. B. `http://192.168.1.20:3000`)
- Wizard wartet auf gruene Checks, dann `Create`

## Schritt 4: Test

- Oeffne `https://<subdomain>.<deine-domain>`
- Wenn die Seite laedt, ist alles korrekt

## Nächster sinnvoller Schritt

- Aktiviere optional `Auth Page` fuer sensible Dienste
- Lege weitere Benutzer statt nur `admin` an
