# 🛠️ Entwicklungs-Setup

Diese Anleitung beschreibt, wie du die Event-WebApp lokal installierst, entwickelst und testest.

## Voraussetzungen

Stelle sicher, dass folgende Tools auf deinem System installiert sind:

* **Node.js** (empfohlen: ≥ v18)
* **pnpm** (Paketmanager, empfohlen: ≥ v8)
* **Git** (zum Klonen des Repositories)

## Projekt installieren

```bash
# Repository klonen
git clone https://github.com/FJXHI/Event-WebApp.git
cd event-webapp

# Abhängigkeiten installieren
pnpm install
```

## Entwicklungsserver starten

```bash
pnpm dev
```

Die App ist nun unter `http://localhost:5173` verfügbar.

## Projektstruktur (Kurzüberblick)

```bash
src/
├── assets/             # Bilder und statische Inhalte
├── components/         # Vue-Komponenten
├── views/              # Seitenansichten
├── router/             # Vue-Router-Konfiguration
├── scripts/            # Konfiguration & Funktionen
├── main.ts             # Einstiegspunkt der App
```