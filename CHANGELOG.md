# Changelog

Technische Änderungen am Ruderradar, nach [Keep a Changelog](https://keepachangelog.com/de/1.1.0/) und [Semantic Versioning](https://semver.org/lang/de/).
Für Nutzer formulierte Neuerungen stehen in [RELEASE_NOTES.md](RELEASE_NOTES.md); die App zeigt sie unter „Was ist neu“.

## [Unreleased]

### Geändert
- Schiffsdaten (`ships.json`) kommen aus dem Branch `data` des [Schiffsradars](https://github.com/SquaredP/schiffsradar); das Ruderradar sammelt nicht mehr selbst

### Entfernt
- Eigener Sammler (`collector/`, `regions.json`) und Workflow `data.yml`; damit entfällt auch das Secret `AISSTREAM_API_KEY`

## [0.1.0] - 2026-12-14

### Hinzugefügt
- Ableger von [schiffsradar](https://github.com/SquaredP/schiffsradar) (Stand 2026-11-25)
- Ruder-Ampel unter „Mein Ort“ (`rowVerdict`, Grenzwerte in `RULES`)
- Wetter über Open-Meteo (`loadWx`, 10 Minuten Zwischenspeicher)
- Sonnenzeiten und bürgerliche Dämmerung auf dem Gerät (`sunTimes`, NOAA)
- Abfluss (`Q`) und Strömung (`VA`) am nächsten Pegel
- Ebene „Regatten“ aus `regatten.json`
- Versionskennung `<meta name="app-version">` in `index.html`

### Geändert
- Workflows getrennt: `data.yml` sammelt AIS-Daten in den Branch `data`, `app.yml` baut und veröffentlicht nur die Seite, `release.yml` legt bei Tags `v*` einen GitHub-Release an
- Seite liest `ships.json` von `raw.githubusercontent.com/…/data/` statt aus `data/ships.json` der Pages-Seite
- Sammler liest den letzten Stand aus dem Branch `data` (`PREVIOUS_FILE`) statt von der Pages-Adresse
- „Was ist neu“ liest `RELEASE_NOTES.md` (vorher `CHANGELOG.md`)
- Eigene Speicherschlüssel (`rr.`, IndexedDB `ruderradar`), getrennt vom Schiffsradar auf derselben Domain
