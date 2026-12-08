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
2. Code liegt auf GitHub? `github_connection_status` mit `repository`, dann `create_project` mit `repository`.
   **GitHub-Freigabe:** Hostenberg braucht Lesezugriff auf das Repository, damit es bei jedem Push
   automatisch neu baut (wie bei Railway) – einmal pro Repository. Fehlt sie, liefern die Werkzeuge
   `freigabe_url` und `satz_fuer_nutzer`: dem Nutzer genau diesen Link und Satz nennen, dann
   `github_connection_status` mit `repository` und `wait_seconds: 120` aufrufen und ohne Rückfrage
   weitermachen, sobald er gespeichert hat. Will er GitHub nicht freigeben: `upload_code` (dann baut ein
   `git push` nicht automatisch).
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

### Daten mitnehmen (Datenbank, Bucket)

Reihenfolge: Bestand lesen (Dienste, Variablen, PostgreSQL-Version, Buckets, Volumes, Domains) → Projekt und
Dienste anlegen → Variablen per Pipe → `create_database` (gleiche oder neuere Version, Standard 18) → App einmal
leer deployen → Daten holen → Zeilenzahlen mit der Quelle vergleichen → testen → `add_domain` → alten Anbieter
nur anhalten, nicht löschen. Hintergrundaufgaben (Mails, Abbuchungen) erst nach dem Umschalten der Domain
einschalten – sonst laufen sie doppelt.

```sh
# Datenbank direkt per Pipe (kein Dump auf der Platte):
railway ssh --service Postgres -- pg_dump -Fc -U postgres railway | npx hostenberg db import <projekt>
# App legt ihr Schema selbst an (Migrationen, eigene Rollen/RLS): erst deployen, dann nur Daten laden
pg_dump -Fc "$ALTE_URL" | npx hostenberg db import <projekt> --mode data_only

# Bucket: Zugangsdaten der Quelle per Pipe als IMPORT_S3_* setzen, dann import_bucket aufrufen
railway variables --service <bucket> --kv | npx hostenberg vars import <projekt> --only ACCESS_KEY_ID,SECRET_ACCESS_KEY --prefix IMPORT_S3_
```

- `import_database` liefert denselben Befehl und ein Ticket; Ergebnis (Zeilen je Tabelle) mit `get_import`.
  Vorher wird automatisch gesichert. `data_only` leert alle Tabellen und lädt in einer Transaktion – bei
  Fehler bleibt alles, wie es war.
- `import_bucket` (Railway: Endpoint `https://t3.storageapi.dev`, `url_style: virtual-host`) kopiert im
  Hintergrund, überspringt Gleiches beim zweiten Lauf und löscht danach `IMPORT_S3_*`. Kurz vor dem
  Umschalten noch einmal laufen lassen.
- Ein Dump aus PostgreSQL 18 geht nicht in eine 17er-Datenbank.

## Grenzen (offen sagen)

- Löschen (Projekte, Datenbanken, Backups, Schlüssel) geht absichtlich nur im Dashboard.
- Werte von Variablen werden nie zurückgegeben, nur Namen.
- Hintergrund-Worker ohne Port, Redis und Cron-Jobs gibt es noch nicht.
- Ein Server, keine Hochverfügbarkeit.
