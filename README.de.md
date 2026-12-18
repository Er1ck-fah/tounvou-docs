<div align="center">

# Tounvou

**Verwaltungsplattform für eine Deutschsprachschule mit mehreren Standorten**
Schulverwaltung · Unterricht · Finanzen · Steuerung, auf Französisch und Deutsch

![Go](https://img.shields.io/badge/Go-1.23-00ADD8?logo=go&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-compose-2496ED?logo=docker&logoColor=white)
[![Lizenz: CC BY 4.0](https://img.shields.io/badge/Lizenz-CC%20BY%204.0-lightgrey.svg)](LICENSE)

<img src="docs/screenshots/tableau-de-bord.png" alt="Dashboard" width="900">

[Français](README.md) · [English](README.en.md) · **Deutsch**

</div>

> Öffentliches Dokumentations-Repository. Der Quellcode von Tounvou ist privat.

> Die Benutzeroberfläche ist auf Französisch und Deutsch verfügbar. Die
> weiterführende Dokumentation (Architektur, Beitragsleitfaden, Änderungsprotokoll)
> ist auf Französisch verfasst.

## Inhalt

- [Ausgangslage](#ausgangslage)
- [Funktionen](#funktionen)
- [Rollen und Rechte](#rollen-und-rechte)
- [Screenshots](#screenshots)
- [Architektur](#architektur)
- [Qualität und Tests](#qualität-und-tests)
- [Produktivbetrieb](#produktivbetrieb)
- [Sicherheit](#sicherheit)
- [Code-Struktur](#code-struktur)
- [Dokumentation](#dokumentation)
- [Lizenz](#lizenz)

## Ausgangslage

Ein Deutschsprachzentrum in Kamerun nimmt jeden Monat neue Lernende auf, von
Niveau A1 bis C1. Jedes Niveau dauert zwei Monate: Unterricht an fünf von sieben
Tagen, jeden Samstag eine Lernerfolgskontrolle, eine Abschlussprüfung und ab B1
die TELC-Prüfung. Die Kursgebühren werden in höchstens vier Raten innerhalb von
30 Tagen bezahlt. Mehrere Standorte mit eigener Koordination und eigenem
Sekretariat werden von der Leitung (Admin, Geschäftsführung, Gesamtkoordination)
beaufsichtigt.

Tounvou ersetzt Papierlisten und Tabellen durch eine einzige Anwendung, in der
jede Person **nur ihre** Standorte sieht und **nur das tun kann, was ihre Rechte
erlauben**.

## Funktionen

| Bereich | Was die Anwendung leistet |
|---|---|
| **Schulverwaltung** | Monatliche Kursstarts, Klassen und Jahrgänge je Niveau, Lernendenakten (Dublettenerkennung, begründete Sperrung), Excel/CSV-Import mit Prüfung vor dem Speichern, Excel-Export |
| **Unterricht** | Automatisch erzeugter Stundenplan (Kurse, Nachhilfe, Samstagsprüfungen) mit Konflikterkennung, Anwesenheit je Sitzung bestätigt, nach Modulen gewichtete Noten, Niveauaufstieg nach konfigurierbaren Regeln, TELC-Termine |
| **Lehrkräfte** | Verzeichnis, Verfügbarkeiten, Arbeitsbelastung, Beurteilungen; Anwesenheitserfassung des Personals durch das Standortsekretariat |
| **Finanzen** | Automatische Rechnungsstellung (Anmeldegebühr nur für Neue, Kursgebühr in 1 bis 4 Raten), Kasse mit mehreren Zahlungsarten (bar, Orange Money, MTN MoMo, Überweisung), Quittungen, **Entlastungsbescheinigung je Rate**, Zahlungsrückstände und Mahnungen, protokollierte Stornierungen, Lernmaterial-Kits |
| **Steuerung** | Dashboard, **Finanzübersicht** (fakturiert / eingenommen / offen nach Niveau, Klasse und Standort; Altersstruktur der Rückstände; Excel-Export für die Buchhaltung), Standortkarten (Auslastung, Team, Anwesenheit, offene Beträge) |
| **Dokumente** | Abschluss- und Teilnahmebescheinigungen, nummeriert und identisch nachdruckbar |
| **Lernenden- / Elternportal** | Vom Sekretariat eröffnetes Konto: Zahlungsplan und Entlastungen, veröffentlichte Noten, Anwesenheit, kommende Sitzungen, Bescheinigungen |
| **Verwaltung** | Konten, **bearbeitbare Gruppen und Rechte** (begrenzte Delegation), Gebührensätze, Räume, Einstellungen, durchsuchbares und exportierbares Aktivitätsprotokoll, Benachrichtigungszentrale, Überwachung der Sicherungen |

## Rollen und Rechte

29 Einzelrechte, gebündelt in Gruppen, die der Administrator bearbeiten kann;
jede Gruppe kann jedes Recht erhalten. Mitgelieferte Rollen:

| Rolle | Geltungsbereich | Typische Rechte |
|---|---|---|
| Administrator | alle Standorte | alles, einschließlich Gruppen, Einstellungen und Sicherungen |
| Geschäftsführung (DG) | alle Standorte | Aufsicht, Finanzen, Aktivitätsprotokoll, Verwaltung der Standorte und Standortkonten |
| Gesamtkoordination (CG) | alle Standorte | Aufsicht, Klassen, Stundenpläne, Beurteilung der Lehrkräfte |
| Standortkoordination | eigener Standort | Schulverwaltung, Unterricht, Anwesenheit, Finanzen (lesend) |
| Sekretariat | eigener Standort | Anmeldungen, Kasse und Entlastungen, Personalanwesenheit, Import |
| Lehrkraft / Tutor | eigene Klassen | Anwesenheit, Noten, Aufstiegsvorschläge |
| Lernende / Eltern | eigene Akte | Lernendenportal (nur lesend) |

Der Server ist die einzige Instanz, die entscheidet: Die Oberfläche blendet
Unerlaubtes aus, die API lehnt es ab und protokolliert den Versuch.

## Screenshots

| Lernendenakte | Finanzübersicht |
|---|---|
| <img src="docs/screenshots/dossier-apprenant.png" alt="Lernendenakte" width="440"> | <img src="docs/screenshots/tableau-financier.png" alt="Finanzübersicht" width="440"> |

| Standortkarten | Dashboard |
|---|---|
| <img src="docs/screenshots/campus.png" alt="Standortkarten" width="440"> | <img src="docs/screenshots/tableau-de-bord.png" alt="Dashboard" width="440"> |

<sub>Aufnahmen mit generierten Demodaten (fiktive Namen), französische Oberfläche.</sub>

## Architektur

```mermaid
flowchart LR
    U["Browser<br/>React + TypeScript"] -->|HTTPS| P["TLS-Reverse-Proxy"]
    P --> N["nginx<br/>statische Dateien, CSP"]
    N -->|/api/| A["Go-API<br/>net/http"]
    A --> D[("MySQL 8.4")]
    B["scripts/backup.sh<br/>cron"] -->|Dump + Protokoll| D
```

- **Modularer Monolith**: eine Go-API (Standardbibliothek, ohne Framework) und
  eine React-SPA, als zwei Container hinter nginx bereitgestellt.
- **Reine Geschäftsregeln** (`internal/domain`): Zahlungspläne, Noten,
  Niveauaufstieg, Stundenplankonflikte … ohne Datenbank getestet (94–100 % Abdeckung).
- **Standorttrennung** in jeder SQL-Abfrage auf Grundlage der Benutzerrechte,
  die bei jedem Aufruf neu aus der Datenbank gelesen werden.
- **Versionierte SQL-Migrationen**, in das Binary eingebettet und beim Start angewendet.

Details und Designentscheidungen (auf Französisch): [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Qualität und Tests

```bash
bash scripts/test.sh                  # → „TOUS LES TESTS PASSENT“ (alle Tests bestanden)
```

| Ebene | Inhalt |
|---|---|
| Go-Unit-Tests | 112 Testfunktionen; Geschäftsregeln zu 94–100 % abgedeckt |
| Integration | 18 Suiten gegen eine echte MySQL-Datenbank: Rechte, Standorttrennung, Finanzen, Protokoll … |
| Oberfläche | 102 Tests mit Vitest und Testing Library, strikte TypeScript-Typisierung |
| CI | GitHub Actions bei jedem Push und Pull Request: gofmt, go vet, Tests mit `-race`, MySQL-Integration, Tests und Build der Oberfläche, Build der Docker-Images |

## Produktivbetrieb

```bash
cp .env.example .env                  # jeden Wert ausfüllen
openssl rand -base64 48               # für JWT_SECRET und die MySQL-Passwörter
docker compose -f docker-compose.prod.yml --env-file .env up -d --build
```

- Mit `APP_ENV=production` **verweigert die API den Start**, wenn ein Geheimnis
  fehlt, zu kurz ist oder noch einen Entwicklungswert hat.
- Nur die Oberfläche wird veröffentlicht (standardmäßig `127.0.0.1:8000`).
  Datenbank und API sind nicht erreichbar: nginx leitet `/api/` weiter. Einen
  HTTPS-Reverse-Proxy (Caddy, Traefik, nginx) vorschalten; nie über reines HTTP
  bereitstellen.
- Aktualisierung: `git pull`, dann derselbe Befehl; Migrationen laufen
  automatisch. Vorher eine Sicherung anlegen.
- `ADMIN_PASSWORD` wird nur beim Anlegen des Kontos gelesen: danach das Passwort
  unter „Mein Profil“ ändern und die Variable leeren.

### Sicherungen

```bash
scripts/backup.sh -f docker-compose.prod.yml
```

Konsistenter Dump (`--single-transaction`), komprimiert und vor dem Aufbewahren
**überprüft**, mit Rotation (`BACKUP_KEEP_DAYS`). Jeder Lauf, ob erfolgreich
oder nicht, wird erfasst: Die Anwendung warnt den Administrator, wenn die letzte
Sicherung fehlgeschlagen oder älter als 26 Stunden ist (Verwaltung › Sicherungen).

```cron
0 2 * * * cd /srv/tounvou && scripts/backup.sh -f docker-compose.prod.yml >> backups/backup.log 2>&1
```

Wiederherstellung (vorher wird eine Sicherheitskopie erstellt):

```bash
scripts/restore.sh backups/tounvou-JJJJMMTT-HHMMSS.sql.gz --yes -f docker-compose.prod.yml
docker compose -f docker-compose.prod.yml restart api
```

Regelmäßig eine Wiederherstellung in eine andere Datenbank testen
(`scripts/restore.sh DATEI --yes --db tounvou_verif`) und die Sicherungen
außerhalb des Servers aufbewahren.

## Sicherheit

- Gehashte Passwörter (bcrypt); signierte Sitzungen (HS256) mit 12 Stunden
  Gültigkeit; Rechte und Kontostatus werden bei jeder Anfrage neu gelesen, ein
  Entzug wirkt also sofort.
- Schutz vor Brute-Force-Angriffen: 15 Minuten Sperre nach 5 Fehlversuchen je
  Kennung oder 30 je Adresse.
- Standorttrennung; eine delegierte Person vergibt nur Rechte, die sie selbst besitzt.
- Aktivitätsprotokoll aller Schreibvorgänge, Anmeldungen, Exporte und
  abgelehnten Zugriffe (nie Anfrageinhalte oder Passwörter).
- nginx: strikte CSP (keine externen oder Inline-Skripte), Schutz vor Einbettung
  in Frames, `nosniff`.

Sicherheitslücke melden: [SECURITY.md](SECURITY.md).

## Code-Struktur

```
backend/
  cmd/api            Einstiegspunkt: Konfiguration, Migrationen, HTTP-Server
  cmd/demo           Generator für Demodaten
  internal/domain    reine Geschäftsregeln (ohne E/A), mit Unit-Tests
  internal/store     MySQL-Zugriff (Abfragen, Transaktionen)
  internal/api       Routen, Rechteprüfung, Protokoll; Integrationstests z*_integration_test.go
  internal/auth      Tokens, Rechte, Gruppen
  migrations         versioniertes SQL-Schema (001 → 014)
frontend/src
  pages/             ein Bildschirm je Modul
  nav.tsx            Menü und erforderliches Recht je Eintrag
  i18n.tsx           französische / deutsche Texte
docs/                Architektur, Lastenheft, Entwürfe, Importvorlagen
scripts/             Tests, Sicherung, Wiederherstellung
```

## Dokumentation

| Dokument | Inhalt |
|---|---|
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Architektur, Sicherheitsmodell, Designentscheidungen (FR) |
| [docs/cahier-des-charges.txt](docs/cahier-des-charges.txt) | Anforderungen der Schule (FR) |
| [CHANGELOG.md](CHANGELOG.md) | Änderungsprotokoll (FR) |

## Lizenz

Diese Dokumentation (Texte und Screenshots) steht unter der Lizenz
[Creative Commons Namensnennung 4.0 International](https://creativecommons.org/licenses/by/4.0/deed.de)
([vollständiger Text](LICENSE)). Sie dürfen sie teilen und bearbeiten, auch
kommerziell, sofern Sie „Tounvou“ und dieses Repository nennen und Änderungen
kenntlich machen.

Die Software Tounvou selbst fällt nicht unter diese Lizenz: Ihr Quellcode ist privat.
