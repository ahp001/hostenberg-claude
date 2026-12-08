---
name: use-hostenberg
description: Web-Apps mit Hostenberg online bringen – Hosting auf Servern in Deutschland (PaaS wie Railway). Verwenden, wenn der Nutzer etwas online stellen, deployen oder hosten will, eine Datenbank oder eigene Domain braucht, Logs oder einen fehlgeschlagenen Build ansehen will, von Railway, Vercel, Heroku, Render oder Fly umziehen will, DSGVO-/EU-/Deutschland-Hosting sucht oder Hostenberg erwähnt.
---

# Hostenberg bedienen

Hostenberg hostet Web-Apps auf Servern in Deutschland. Ein Projekt hat einen oder mehrere Dienste
(Container), auf Wunsch eine PostgreSQL-Datenbank und einen Bucket. Bedient wird es über die
Werkzeuge des Connectors `hostenberg` (dieses Plugin bringt ihn mit).

Ausführliche, immer aktuelle Doku: https://app.hostenberg.de/llms.txt – bei Unklarheiten zuerst dort nachsehen.

## Verbinden

- Sind die Werkzeuge `mcp__hostenberg__*` (oder `mcp__plugin_hostenberg_hostenberg__*`) da, aber jeder Aufruf
  meldet „nicht angemeldet“: dem Nutzer sagen „Gib `/mcp` ein, wähle hostenberg → Authenticate und klicke im
  Browser auf ‚Erlauben‘.“ Er muss keinen Schlüssel kopieren.
- Klappt die Anmeldung im Browser nicht (entfernter Rechner, SSH, Erweiterung ohne Rücksprung):
  `npx hostenberg login` im Terminal ausführen (zeigt einen Code, Nutzer bestätigt im Browser), danach
  `npx hostenberg setup claude` und Claude Code neu laden. Ohne Connector geht jedes Werkzeug auch direkt:
  `npx hostenberg call <werkzeug> project=<name>`.
- Hat der Nutzer noch kein Konto: Er meldet sich auf der Anmeldeseite mit GitHub an.
- Schlüssel (`hb_…`) nie im Chat verlangen und nie ausgeben.

## Ablauf „bring das online“

1. `start` – Stand des Kontos und Verhaltensregeln holen.
2. Code liegt auf GitHub? `github_connection_status`, dann `create_project` mit `repository`.
   Sonst `create_project` ohne Repository und `upload_code` (liefert einen fertigen Befehl, der den
   Ordner hochlädt – `.env` und Schlüssel werden dabei ausgelassen).
3. Braucht die App eine Datenbank: `create_database` (setzt `DATABASE_URL`). Speichert sie Dateien:
   `add_volume`. Variablen: `set_variables`.
4. `deploy` – wartet auf das Ergebnis. Bei „failed“: `get_build_logs` lesen, Ursache im Code beheben,
   erneut `deploy`. Startet die App, antwortet aber nicht: `get_app_logs`.
5. Adresse dem Nutzer nennen (`https://<projekt>.hostenberg.app`). Eigene Domain: `add_domain`, die
   DNS-Einträge dem Nutzer nennen, dann `get_domain_status` wiederholen.

Build: Hat das Repo ein `Dockerfile`, wird es verwendet, sonst erkennt Hostenberg die Sprache selbst
(Railpack). Die App muss auf der Umgebungsvariable `PORT` lauschen.

## Umzug von Railway, Vercel, Heroku & Co.

Variablen nicht einzeln abtippen und Werte nicht durch den Chat schicken, sondern per Pipe übernehmen:

```sh
railway variables --kv    | npx hostenberg vars import <projekt> --dry-run   # erst nur Namen prüfen
railway variables --kv    | npx hostenberg vars import <projekt>
heroku config -s -a <app> | npx hostenberg vars import <projekt>
vercel env pull .env.vercel && npx hostenberg vars import <projekt> --file .env.vercel
```

- `RAILWAY_*`, `VERCEL_*`, `PORT` usw. werden weggelassen; Hostenberg setzt eigene.
- Meldet das Programm, dass `DATABASE_URL` noch auf den alten Anbieter zeigt: auf
  `${{Postgres.DATABASE_URL}}` umstellen, nachdem die Daten umgezogen sind. Railway-Verweise wie
  `${{Postgres.DATABASE_URL}}` oder `${{NAME}}` funktionieren unverändert.
- Mehrere Dienste eines Railway-Projekts: `create_service` im selben Projekt, ansprechen als `projekt/dienst`.

## Grenzen (offen sagen)

- Löschen (Projekte, Datenbanken, Backups, Schlüssel) geht absichtlich nur im Dashboard.
- Werte von Variablen werden nie zurückgegeben, nur Namen.
- Hintergrund-Worker ohne Port, Redis und Cron-Jobs gibt es noch nicht.
- Ein Server, keine Hochverfügbarkeit.
