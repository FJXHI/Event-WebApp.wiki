# Data Structure of the JSON Files

This page describes the JSON data model for the Event WebApp. All JSON files are located in the folder `\Event-WebApp\Event-WebApp\public\data\`.

The data is divided into various JSON files:
- `eventInfo.json`: General information about the event
- `acts.json`: Details about the involved acts
- `stages.json`: Information about the stages
- `performances.json`: Detailed information about the individual performances

Fields marked with a `?` are optional and do not need to be filled in.

Images are loaded from the directory `\Event-WebApp\Event-WebApp\public\images\`. The path must be specified relative to this folder. Example: `"image": "demo-act.jpg"` for the file at the path `\Event-WebApp\Event-WebApp\public\images\demo-act.jpg`.

---

## `eventInfo.json` – Event Information

This file contains the basic information about the event.

```ts
{
    "id": number, // Unique ID of the event
    "title": string, // Title of the event
    "subtitle"?: string, // Optional subtitle
    "short-description"?: string, // (Not in use) Short description
    "description"?: string, // Detailed description
    "backgroundImage"?: string, // Path to the background image
    "logo"?: string, // (Not in use) Path to the logo
    "startDate"?: string, // Start date in the format YYYY-MM-DD
    "endDate"?: string, // End date in the format YYYY-MM-DD
    "location"?: // Event location with address and GPS data
        {
        "name"?: string, // Name of the venue
        "address"?: {
            "street"?: string, // Street and house number
            "postal_code"?: string, // Postal code
            "city"?: string, // City
            "country"?: string // Country
        },
        "gps"?: { // GPS coordinates
            "latitude": number, // Latitude
            "longitude": number // Longitude
        }
        },
    "about"?: [ // Additional information about the festival (e.g. rules, services)
        {
        "id": number, // Unique ID of the information
        "name": string, // Name of the information
        "subtitle"?: string, // Subtitle of the information
        "icon"?: string, // Optional icon
        "text": string // Text of the information
        }
    ]
}
```

---

## `acts.json` – Acts

Each act is described by the following properties:

```ts
{
    "id": number, // Unique ID of the act, serves as the primary key
    "name": string, // Name of the act (e.g., artist or band)
    "subname"?: string, // Optional additional name or subtitle of the act
    'act-type': string[], // (Not in use) List of types of the act (e.g., "Artist", "Band")
    "tags": Tag[ // List of tags describing genres or other characteristics of the act
        { 
            "name": string, // Name of the tag, e.g., genre (e.g., "Rock", "Pop")
            "visible": boolean // Indicates whether the tag is visible to the user
        },
    ],
    'id-name'?: string, // Unique name for the URL link. If not specified, the ID will be used for the link
    'short-description'?: string, // (Not in use) Short description of the act
    "description"?: string, // Detailed description of the act
    "image"?: string, // Path to the image of the act
    "weblinks"?: Weblink[ // Optional list of web links (e.g., social media links or official websites)
        {
            "name": string, // Name of the web link, e.g., "Facebook", "Instagram"
            "url": string // URL of the web link
        },
    ],
}
```

---

## `stages.json` – Stages

This file describes the stages.

```ts
{
    "id": number; // Unique ID of the stage
    "name": string; // Name of the stage
    "id-name": string; // Unique name for the URL link. If not specified, the ID will be used for the link
    "short-description"?: string; // Short description
    "description"?: string; // Detailed description
    "location"?: number[]; // GPS coordinates [latitude, longitude]
    "address"?: { // Address of the stage
        "street"?: string, // Street and house number
        "postal_code"?: string, // Postal code
        "city"?: string, // City
        "country"?: string // Country
    },
    "image"?: string; // (Not in use) Path to the image of the stage
    "capacity"?: number; // (Not in use) Maximum capacity
    "visible"?: boolean; // (Not in use) Visibility of the stage
    "type"?: string; // (Not in use) Type of the stage (e.g., Open-Air, Indoor)
    "features"?: string[]; // (Not in use) List of special features (e.g., VIP area)
    "url"?: string; // Website of the stage
}
```

---

## `performances.json` – Performances

This file describes the individual performances.

```ts
{
    "id": number, // Unique ID of the performance
    "actsIDArr": number[], // List of IDs of the involved acts
    "stageID": number, // ID of the stage
    "id-name"?: string, // Unique name for the URL link. If not specified, the ID will be used for the link
    "name"?: string, // Optional name of the performance, if empty the name of the acts will be used
    "short-description"?: string, // (Not in use) Short description
    "description"?: string, // Detailed description
    "start_time": string, // Start time (ISO format) (e.g., "2025-03-24T18:00:00Z")
    "end_time": string, // End time (ISO format)
    "date": string, // Date of the performance (YYYY-MM-DD)
    "status"?: string, // (Not in use) Status of the performance (e.g., "active", "canceled")
    "type"?: string, // (Not in use) Type of the performance (e.g., "Concert", "Workshop")
    "tags"?: string[], // (Not in use) List of categories (e.g., "electronic", "rock")
    "ticket"?: boolean, // (Not in use) Indicates whether tickets are required
    "ticket_info"?: { // (Not in use) Detailed ticket information
        available?: boolean; // Indicates whether tickets are available
        price?: number; // Price of the ticket
        currency?: string; // Currency for the ticket price (e.g., "EUR")
        url?: string; // URL to purchase tickets
    },
    "url"?: string; // URL for more information about the performance or for a live stream
}
```