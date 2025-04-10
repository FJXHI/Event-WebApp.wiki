# 🚀 Features 

Diese Seite gibt einen Überblick über die Hauptfunktionen der Festival-WebApp – von der Programmübersicht bis hin zu Filter-, Kartenfunktionen. Ziel ist es, Nutzer*innen eine einfache, schnelle und flexible Planung ihres Festivalbesuchs zu ermöglichen.

> Siehe auch: [🧪 Geplante Features](Features-DE#-geplante-features)  
> Bei Fragen oder Feedback: einfach ein [Issue erstellen](https://github.com/fjxhi/Event-WebApp/issues)!

## 🕒 Timetable (Programmübersicht)

Alle Veranstaltungen werden in zwei unterschiedlichen Ansichten dargestellt:

### 📊 [Tabellenansicht](https://fjxhi.github.io/Event-WebApp/schedule?view=table)
- Klassische Kalenderansicht mit Zeitachse (horizontal) und Bühnen (vertikal)
- Event-Kacheln mit Künstlernamen oder Eventtitel
- Automatische Berechnung von Position und Länger der Events
- Farbige Darstellung je nach Event-Typ  
  **_Geplant:_** Tooltip mit Zusatzinformationen bei Hover

### 📋 [Listenansicht](https://fjxhi.github.io/Event-WebApp/schedule?view=list)

- Gruppierung nach Datum und Startzeit
- Zeigt Künstlernamen/Eventtitel, Bühne, Uhrzeit und Genre-Tags
- Ideal für mobile Endgeräte
- Link zur Detailansicht über `id-name` oder (falls nicht vorhanden) numerische Event-ID
- Filterbare Darstellung nach verschiedenen Kriterien


## ⭐ Favoritenfunktion


- Künstler, Veranstaltungen und Bühnen können als Favorit markiert werden
- Favoritenansicht über [diese Seite](https://fjxhi.github.io/Event-WebApp/favorites) erreichbar
- Durch Klick auf das Herzsymbol in der Navigationsleiste wird auf Favoriten gefiltert (`?fav=true`)
- Lokale Speicherung im Browser (offline verfügbar)
- In den Einstellungen könnten alle Favoriten zentral gelöscht werden.


## 🎛️ Filter

- Filterbar nach:
  - Bühnen
  - Tags (Genres)
  - Event-Typ (z.B. Konzert, Workshop)
- Mehrfachauswahl möglich, Filter sind kombinierbar
- Aktive Filter werden visuell hervorgehoben
- **Aktuell** nur in der Listenansicht verfügbar  
  **_Geplant:_** Ausweitung auf Tabellenansicht sowie Künstler und Bühnen.

## 🔍 Suche

- Volltextsuche über Künstlernamen, Eventtitel, Beschreibungen und Bühnennamen
- Funktioniert in Kombination mit Filtern
- Verfügbar in Event, Bühnen und Künstleransicht.

## 🎨 Design

- **Konfigurierbares Farbschema** – Anpassung des Stils für jedes Event.
- **Darkmode** – Kontrastreiches Design für die Nacht
- Umschaltbar in den Einstellungen (Hell, Dunkel, System), Standart ist System

## 🗺️ Kartenansicht

### 🧭 Interaktive Karte
- Zeigt Bühnen und weitere POIs (z. B. Food-Stände, Info-Punkte) auf dem Gelände 
- Filterbar nach Standort-Kategorien (z.B. Bühnen, Food, Info)
- Direkte Verlinkung von Events zu Bühnen auf der Karte
    **_Geplant:_**  Anzeige des aktuellen Standorts des Nutzers

### 🗺️ Schematische Karte *(in Planung)*

- Vereinfachte, abstrahierte Darstellung des Geländes
- Ideal für schnelle Orientierung


## ℹ️ Detailansichten

Für Künstler*innen, Bühnen und Veranstaltungen gibt es je eine eigene Detailseiten mit umfassenden Informationen.

**Veranstaltung:**
- Name, Zusatzname
- Beschreibung
- Link zu einer Webseite

**Künstler*in:**
- Künstler Bild
- Beschreibung
- Links zu Social Media

**Bühne:**
- Name, Adresse
- Beschreibung
- GPS-Koordinaten



## ⚙️ Konfigurierbare Event-Daten

Alle Information zum Event und das Line-Up werden über JSON-Dateien verwaltet.
Mehr dazu in [**JSON Datenstruktur**](JSON-Data-DE).

## 📱 Progressive Web App (PWA)

Die WebApp ist als PWA verfügbar – das bedeutet:

* Offline-Nutzung möglich
* App-ähnliche Benutzererfahrung
* Optimiert für Smartphones und Tablets


## 🌍 Mehrsprachigkeit

Die App unterstützt mehrere Sprachen mithilfe von [`vue-i18n`](https://github.com/intlify/vue-i18n).

- In den Einstellungen gibe es den Punkt **Sprache**, durch ein Klick auf diesen wird zur nächsten Sprache umgeschalt. (**_Anpassung geplant_**)
- Aktuell verfügbare Sprachen: **Deutsch** und **Englisch**
- Übersetzungsdateien befinden sich unter `src/locales/`

## 🏷️ Weitere Funktionen

- **Farbige Tags** – Die Farben der Tags werden automatisch per Hashfunktion generiert

## 🧪 **Geplante Features**

- 📆 **Kalender-Export** -  Veranstaltungen können als `.ics`-Dateien exportiert und in externe Kalender (Google, Apple etc.) integriert werden

- 🕒 **Countdown für nächste Favoriten** - Zeigt an, wann der nächste gespeicherte Lieblings-Act beginnt

- 📍 **Live-Standortanzeige** -  Anzeige der aktuellen Nutzerposition auf der interaktiven Karte

* 📢 **Festival-Newsfeed** -  Benachrichtigungen und Neuigkeiten von den Veranstaltern (z. B. Änderungen, Überraschungsgigs)

### 📆 Kalender-Export (geplant)

- Export einzelner Veranstaltungen im `.ics`-Format
- Direkt aus der Detailansicht heraus möglich
- Kompatibel mit Google Kalender, Apple Kalender & Co.

### News-Feed (geplant)

- News-Feed und Benachrichtigungn über Firebase
- Firebase aktuell Fehleranfällig

## 💡 **Mögliche Erweiterungen**


- 🔔 Push-Benachrichtigungen für Favoriten (z. B. „Dein Act startet in 10 Minuten“)
- 🍔 Food-Angebotsübersicht mit Filteroptionen (z. B. vegan, glutenfrei)
- 📝 Notizfunktion für Acts („Unbedingt wiedersehen!“)
- 👥 Social Features (z. B. Favoriten teilen, gemeinsame Planung)
- 🎧 Integration von Spotify oder Apple Music
- 📸 Medienbereich mit Bildergalerien oder Livestreams
