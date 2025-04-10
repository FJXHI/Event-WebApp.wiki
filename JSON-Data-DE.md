# Datenstruktur der JSON-Dateien

Diese Seite beschreibt das JSON-Datenmodell für die Event-WebApp. Alle JSON-Dateien befinden sich im Ordner `\Event-WebApp\Event-WebApp\public\data\`.

Die Daten sind in verschiedene JSON-Dateien unterteilt:
- `eventInfo.json`: Allgemeine Informationen zum Event
- `acts.json`: Details zu den beteiligten Acts
- `stages.json`: Informationen zu den Bühnen
- `performances.json`: Detaillierte Angaben zu den einzelnen Auftritten

Felder, die mit einem `?` gekennzeichnet sind, sind optional und müssen nicht zwingend ausgefüllt werden.

Bilder werden aus dem Verzeichnis `\Event-WebApp\Event-WebApp\public\images\` geladen. Der Pfad muss relativ zu diesem Ordner angegeben werden. Beispiel: `"image": "demo-act.jpg"` für die Datei mit dem Pfad `\Event-WebApp\Event-WebApp\public\images\demo-act.jpg`.

---

## `eventInfo.json` – Event-Informationen

Diese Datei enthält die grundlegenden Informationen über das Event.

```ts
{
    "id": number, // Eindeutige ID des Events
    "title": string, // Titel des Events
    "subtitle"?: string, // Optionaler Untertitel
    "short-description"?: string, // (Nicht in Verwendung) Kurzbeschreibung
    "description"?: string, // Detaillierte Beschreibung
    "backgroundImage"?: string, // Pfad zum Hintergrundbild
    "logo"?: string, // (Nicht in Verwendung) Pfad zum Logo
    "startDate"?: string, // Startdatum im Format YYYY-MM-DD
    "endDate"?: string, // Enddatum im Format YYYY-MM-DD
    "location"?: // Veranstaltungsort mit Adresse und GPS-Daten
        {
        "name"?: string, // Name des Ortes
        "address"?: {
            "street"?: string, // Straße und Hausnummer
            "postal_code"?: string, // Postleitzahl
            "city"?: string, // Stadt
            "country"?: string // Land
        },
        "gps"?: { // GPS-Koordinaten
            "latitude": number, // Breitengrad
            "longitude": number // Längengrad
        }
        },
    "about"?: [ // Zusätzliche Informationen zum Festival (z. B. Regeln, Services)
        {
        "id": number, // Eindeutige ID der Information
        "name": string, // Name der Information
        "subtitle"?: string, // Untertitel der Information
        "icon"?: string, // Optionales Icon
        "text": string // Text der Information
        }
    ]
}
```

---

## `acts.json` – Künstler (Acts)

Jeder Act wird durch folgende Eigenschaften beschrieben:

```ts
{
    "id": number, // Eindeutige ID des Acts, dient als Primärschlüssel
    "name": string, // Name des Acts (z. B. Künstler oder Band)
    "subname"?: string, // Optionaler Zusatzname oder Untertitel des Acts
    'act-type': string[], // (Nicht in Verwendung) Liste der Arten des Acts (z. B. "Artist", "Band") 
    "tags": Tag[ // Liste von Tags, die Genres oder andere Merkmale des Acts beschreiben
        { 
            "name": string, // Name des Tags, z. B. Genre (z. B. "Rock", "Pop")
            "visible": boolean // Gibt an, ob das Tag für den Benutzer sichtbar ist
        },
    ],
    'id-name'?: string, // Eindeutiger Name für Link URL. Wenn nicht angegebene, wird die ID für den Link verwendet
    'short-description'?: string, // (Nicht in Verwendung) Kurze Beschreibung des Acts
    "description"?: string, // Detaillierte Beschreibung des Acts
    "image"?: string, // Pfad zum Bild des Acts
    "weblinks"?: Weblink[ // Optionale Liste von Weblinks (z. B. Social-Media-Links oder offizielle Websites)
        {
            "name": string, // Name des Weblinks, z. B. "Facebook", "Instagram"
            "url": string // URL des Weblinks
        },
    ],
}
```

---

## `stages.json` – Bühnen

Diese Datei beschreibt die Bühnen.

```ts
{
    "id": number; // Eindeutige ID der Bühne
    "name": string; // Name der Bühne
    "id-name": string; // Eindeutiger Name für Link URL. Wenn nicht angegebene, wird die ID für den Link verwendet
    "short-description"?: string; // Kurzbeschreibung
    "description"?: string; // Ausführliche Beschreibung
    "location"?: number[]; // GPS-Koordinaten [Breitengrad, Längengrad]
    "address"?: { // Adresse der Bühne
        "street"?: string, // Straße und Hausnummer
        "postal_code"?: string, // Postleitzahl
        "city"?: string, // Stadt
        "country"?: string // Land
    },
    "image"?: string; // (Nicht in Verwendung) Pfad zum Bild der Bühne
    "capacity"?: number; // (Nicht in Verwendung) Maximale Kapazität
    "visible"?: boolean; // (Nicht in Verwendung) Sichtbarkeit der Bühne
    "type"?: string; // (Nicht in Verwendung) Typ der Bühne (z. B. Open-Air, Indoor)
    "features"?: string[]; // (Nicht in Verwendung) Liste Besondere Features (z. B. VIP-Bereich)
    "url"?: string; // Webseite der Bühne
}
```

---

## `performances.json` – Auftritte  

Diese Datei beschreibt die einzelnen Auftritte.  


```ts
{
    "id": number, // Eindeutige ID des Auftritts
    "actsIDArr": number[], // Liste der IDs der beteiligten Acts
    "stageID": number, // ID der Bühne
    "id-name"?: string, // Eindeutiger Name für Link URL. Wenn nicht angegebene, wird die ID für den Link verwendet
    "name"?: string, // Optionaler Name des Auftritts, wenn Leer wird der Name der Acts verwendet.
    "short-description"?: string, // (Nicht in Verwendung) Kurzbeschreibung
    "description"?: string, // Ausführliche Beschreibung
    "start_time": string, // Startzeit (ISO-Format) (z. B. "2025-03-24T18:00:00Z")
    "end_time:" string, // Endzeit (ISO-Format)
    "date": string, // Datum des Auftritts (YYYY-MM-DD)
    "status"?: string, // (Nicht in Verwendung) Status des Auftritts (z. B. "aktiv", "abgesagt")
    "type"?: string, // (Nicht in Verwendung) Art des Auftritts (z. B. "Konzert", "Workshop")
    "tags"?: string[], // (Nicht in Verwendung) Liste von Kategorien (z. B. "electronic", "rock")
    "ticket"?: boolean, // (Nicht in Verwendung) Gibt an, ob Tickets benötigt werden
    "ticket_info"?: { // (Nicht in Verwendung) Detaillierte Ticketinformationen
        available?: boolean; // Gibt an, ob Tickets verfügbar sind
        price?: number; // Preis des Tickets
        currency?: string; // Währung für den Ticketpreis (z. B. "EUR")
        url?: string; // URL, um Tickets zu kaufen
    },
    url?: string; // URL für weitere Informationen zum Auftritt oder für Livestream
}
```