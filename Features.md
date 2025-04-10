# 🚀 Features

This page provides an overview of the main features of the Festival WebApp – from the schedule to filters and map functions. The goal is to enable users to plan their festival visit easily, quickly, and flexibly.

> See also: [🧪 Planned Features](Features#-planned-features)
> Questions or feedback? Just [create an issue](https://github.com/fjxhi/Event-WebApp/issues)!

## 🕒 Timetable (Schedule Overview)

All events are displayed in two different views:

### 📊 [Table View](https://fjxhi.github.io/Event-WebApp/schedule?view=table)

* Classic calendar layout with a horizontal time axis and vertical stages
* Event tiles showing artist names or event titles
* Automatic calculation of position and duration of events
* Color-coded by event type
  ***Planned:*** Tooltip with additional info on hover

### 📋 [List View](https://fjxhi.github.io/Event-WebApp/schedule?view=list)

* Grouped by date and start time
* Displays artist name/event title, stage, time, and genre tags
* Ideal for mobile devices
* Link to the detail view using `id-name` or (if not available) numeric event ID
* Can be filtered by various criteria

## ⭐ Favorites

* Artists, events, and stages can be marked as favorites
* Favorite view available via [this page](https://fjxhi.github.io/Event-WebApp/favorites)
* Clicking the heart icon in the navbar filters by favorites (`?fav=true`)
* Stored locally in the browser (offline available)
* All favorites can be centrally deleted in the settings

## 🎛️ Filters

* Filterable by:

  * Stages
  * Tags (genres)
  * Event type (e.g. concert, workshop)
* Multiple selection possible, filters are combinable
* Active filters are visually highlighted
* **Currently** available only in list view
  ***Planned:*** Extension to table view as well as artists and stages

## 🔍 Search

* Full-text search across artist names, event titles, descriptions, and stage names
* Works in combination with filters
* Available in event, stage, and artist views

## 🎨 Design

* **Configurable color scheme** – Styling can be customized per event
* **Dark mode** – High-contrast design for nighttime
* Toggleable in settings (light, dark, system); default is system

## 🗺️ Map View

### 🧭 Interactive Map

* Shows stages and other POIs (e.g. food stands, info points) on the festival grounds
* Filterable by location categories (e.g. stages, food, info)
* Events are directly linked to their stage on the map
  ***Planned:*** Display of the user's current location

### 🗺️ Schematic Map *(in planning)*

* Simplified, abstracted layout of the grounds
* Ideal for quick orientation

## ℹ️ Detail Views

Artists, stages, and events each have their own detail pages with comprehensive information.

**Event:**

* Name, subtitle
* Description
* Link to a website

**Artist:**

* Artist photo
* Description
* Social media links

**Stage:**

* Name, address
* Description
* GPS coordinates

## ⚙️ Configurable Event Data

All event and lineup information is managed via JSON files.
More about this in [**JSON Data Structure**](JSON-Data-EN).

## 📱 Progressive Web App (PWA)

The WebApp is available as a PWA – which means:

* Offline use possible
* App-like user experience
* Optimized for smartphones and tablets

## 🌍 Multilingual Support

The app supports multiple languages using [`vue-i18n`](https://github.com/intlify/vue-i18n).

* In the settings, there's a **Language** option – clicking it switches to the next language (***Improvement planned***)
* Currently available languages: **German** and **English**
* Translation files are located in `src/locales/`

## 🏷️ Additional Features

* **Colored tags** – Tag colors are automatically generated using a hash function

## 🧪 **Planned Features**

* 📆 **Calendar Export** – Events can be exported as `.ics` files for integration with external calendars (Google, Apple, etc.)
* 🕒 **Countdown to Next Favorite** – Displays when your next favorite act starts
* 📍 **Live Location Display** – Shows the user’s current position on the interactive map
* 📢 **Festival News Feed** – Notifications and updates from organizers (e.g. changes, surprise gigs)

### 📆 Calendar Export (Planned)

* Export individual events as `.ics` files
* Directly accessible from the detail view
* Compatible with Google Calendar, Apple Calendar, etc.

### News Feed (Planned)

* News feed and notifications via Firebase
* Firebase currently unstable

## 💡 **Possible Future Additions**

* 🔔 Push notifications for favorites (e.g. “Your act starts in 10 minutes”)
* 🍔 Food offering overview with filters (e.g. vegan, gluten-free)
* 📝 Notes feature for acts (“Must see again!”)
* 👥 Social features (e.g. share favorites, plan together)
* 🎧 Integration with Spotify or Apple Music
* 📸 Media section with photo galleries or livestreams