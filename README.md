# REA – Rechnungen für das eigene Büro

REA ist eine selbst gehostete Rechnungs-App für eine Firma. Sie läuft als Docker-Projekt im eigenen Netz, vorgesehen auf dem Rechner 192.168.2.70.

## Funktionen

- **Kunden** mit Rechnungs-E-Mail, USt-IdNr., Leitweg-ID, eigenem Zahlungsziel und Rechnungsformat
- **Artikel und Leistungen** mit Einheit, Preis und Steuersatz
- **Rechnungen** mit Positionen, Rabatt, 19 %/7 %/0 %, Reverse Charge, Leistungszeitraum, Zahlungen, Storno und Kopie
- **E-Rechnung erstellen**: ZUGFeRD 2 (Profil EN 16931, PDF/A-3 mit eingebettetem XML) oder XRechnung 3.0 (CII)
- **E-Rechnung empfangen**: XRechnung (UBL und CII) und ZUGFeRD/Factur-X hochladen, anzeigen und das Original archivieren
- **Vorlagen**: Briefpapier mit Logo und Akzentfarbe, Nummernkreise, Textbausteine
- **Mahnwesen** mit 4 Stufen, Fristen, Gebühren und Texten (Vorschlag der nächsten Stufe)
- **Geschäftsbriefe** an Kunden als PDF
- **GiroCode** (EPC-QR-Code) auf Rechnungen und Mahnungen, außerdem zum Bezahlen von Eingangsrechnungen
- **Versand per E-Mail** über das eigene Postfach (SMTP)
- **REST-API** mit API-Schlüssel und Dokumentation unter `/api/doku/`

Abgeschlossene Rechnungen sind schreibgeschützt. Korrekturen laufen über eine Stornorechnung. Rechnungsnummern werden lückenlos vergeben.

## Installation auf dem Docker-Host (192.168.2.70)

Voraussetzung: ein Linux-Rechner mit **Docker Engine** und dem Plugin **docker compose** (Version 2). Prüfen mit `docker compose version`. Der Rechner braucht beim ersten Bauen Internetzugang.

1. Code holen:
   ```sh
   sudo mkdir -p /opt/rea && sudo chown $USER /opt/rea
   git clone https://github.com/martikram-cmd/Buero.git /opt/rea
   cd /opt/rea
   ```
2. Einstellungen anlegen:
   ```sh
   cp .env.example .env
   nano .env
   ```
   Mindestens `REA_SECRET_KEY` (z. B. mit `openssl rand -hex 32` erzeugen), `REA_DB_PASSWORD`, `REA_ADMIN_PASSWORD` und die E-Mail-Zugangsdaten eintragen.
3. Datenordner anlegen (manche Docker-Installationen, z. B. auf einer Synology, legen sie nicht selbst an):
   ```sh
   mkdir -p daten/postgres daten/dokumente daten/sicherung daten/caddy
   ```
4. Starten:
   ```sh
   docker compose up -d --build
   ```
   Das erste Bauen dauert einige Minuten.
5. REA ist danach unter `http://192.168.2.70:8100` erreichbar. Anmelden mit `REA_ADMIN_USER` und `REA_ADMIN_PASSWORD`.
6. Unter **Einstellungen → Firmendaten** Firma, Steuernummer bzw. USt-IdNr., Bankverbindung und Logo eintragen.

Auf einer Synology brauchen Docker-Befehle Administratorrechte: `sudo /usr/local/bin/docker compose …` statt `docker compose …`.

Die Container starten nach einem Neustart des Rechners automatisch mit. Status und Protokolle: `docker compose ps` und `docker compose logs -f app`.

Falls eine Firewall aktiv ist, die Ports freigeben, z. B. mit `sudo ufw allow 8100/tcp` und für HTTPS `sudo ufw allow 8443/tcp`.

### HTTPS einrichten (empfohlen)

REA bringt einen eigenen HTTPS-Dienst (Caddy) mit, der ein Zertifikat für das lokale Netz selbst ausstellt.

1. In `.env` setzen: `REA_HOST=192.168.2.70`, `REA_CSRF_TRUSTED_ORIGINS=https://192.168.2.70:8443` und `REA_SECURE_COOKIES=true`.
2. Mit HTTPS starten:
   ```sh
   docker compose --profile https up -d --build
   ```
3. REA unter `https://192.168.2.70:8443` öffnen. Der Browser warnt beim ersten Aufruf, weil das Zertifikat nicht von einer öffentlichen Stelle stammt. Wer die Warnung loswerden will, installiert das Stammzertifikat aus `daten/caddy/caddy/pki/authorities/local/root.crt` auf den eigenen Rechnern als vertrauenswürdig.

Mit HTTPS gilt für alle weiteren Befehle: `docker compose --profile https …` statt `docker compose …`.

## Daten und Sicherung

Alle Daten liegen im Projektordner unter `daten/`:

| Ordner | Inhalt |
|---|---|
| `daten/postgres` | Datenbank |
| `daten/dokumente` | Rechnungs-PDFs, XRechnungen, Mahnungen, Briefe, Eingangsrechnungen |
| `daten/sicherung` | tägliche Datenbanksicherung (14 Tage) |
| `daten/caddy` | HTTPS-Zertifikate (nur mit Profil `https`) |

Für die Aufbewahrungspflicht (8 bzw. 10 Jahre) die Ordner `daten/sicherung` und `daten/dokumente` zusätzlich auf ein anderes Gerät sichern, z. B. täglich per `rsync` auf ein NAS oder eine externe Festplatte.

Wiederherstellen einer Sicherung:

```sh
docker compose exec -T db pg_restore -U rea -d rea --clean < daten/sicherung/rea-JJJJ-MM-TT.dump
```

## Update

```sh
cd /opt/rea
git pull
docker compose up -d --build
```

## Umzug von einer bestehenden Installation

Läuft REA schon auf einem anderen Rechner, dort `docker compose down` ausführen und den kompletten Ordner `daten/` sowie die Datei `.env` in den Projektordner auf 192.168.2.70 kopieren. In `.env` die Adresse auf `192.168.2.70` ändern, dann `docker compose up -d --build`.

## REST-API

Unter Einstellungen einen API-Schlüssel erstellen. Aufruf mit der Kopfzeile `Authorization: Token <Schlüssel>`.

```sh
curl -H "Authorization: Token <Schlüssel>" http://192.168.2.70:8100/api/rechnungen/?status=offen
```

| Endpunkt | Zweck |
|---|---|
| `/api/kunden/` | Kunden lesen, anlegen, ändern |
| `/api/artikel/` | Artikel lesen, anlegen, ändern |
| `/api/rechnungen/` | Rechnungsentwürfe mit Positionen anlegen und ändern |
| `/api/rechnungen/{id}/abschliessen/` | Nummer vergeben, PDF/XML erzeugen |
| `/api/rechnungen/{id}/stornieren/` | Stornorechnung erstellen |
| `/api/rechnungen/{id}/zahlungen/` | Zahlung erfassen |
| `/api/rechnungen/{id}/pdf/`, `/xml/` | Dateien abrufen |
| `/api/eingangsrechnungen/hochladen/` | E-Rechnung einlesen (multipart, Feld `datei`) |

Vollständige Beschreibung: `/api/doku/`.

## Entwicklung

```sh
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
REA_DEBUG=true python manage.py runserver
python manage.py test buero
```

Ohne `REA_DATABASE_URL` wird SQLite unter `data/` verwendet. Für WeasyPrint werden Pango und HarfBuzz benötigt (unter Debian/Ubuntu: `libpango-1.0-0 libpangoft2-1.0-0 libharfbuzz-subset0`).

Die erzeugten E-Rechnungen wurden mit dem offiziellen KoSIT-Validator (1.5.0, XRechnung-Konfiguration 3.0.2) geprüft: XRechnung, ZUGFeRD, Stornorechnung und Reverse Charge ohne Fehler und Warnungen.
