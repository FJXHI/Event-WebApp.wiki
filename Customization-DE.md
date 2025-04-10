# Anpassen der WebApp

Diese Seite beschreibt, wie man grundlegende Anpassungen an der Event-WebApp vornimmst, z. B. Farben, Titel, PWA-Name und Deployment-Einstellungen.

## 🎨 Design, Farbthema & Darkmode 

`base.css`

Die globale Gestaltung erfolgt über die Datei [`src/assets/base.css`](../blob/main/src/assets/base.css). Hier kannst du die Grundfarben ändern.
Die Farbwerte für Light- und Darkmode sind über CSS-Variablen definiert. Diese findest du z. B. in `base.css` unter:

```css
:root {
  --color-primary: #2196f3;
  --color-background: #ffffff;
  /* weitere Farben … */
}

.dark {
  :root {
    --color-background: #121212;
    /* Darkmode-Farben … */
  }
}
```

Passe hier die Farbvariablen an dein gewünschtes Design an.

---

## 🚀 Deployment auf GitHub Pages

Für den automatisierten Deployment-Workflow via GitHub Actions wird ein **GitHub Token** als Secret benötigt.

### GitHub Token (`GH_PAT`)

1. Erstelle unter [Developer Settings > Personal Access Tokens](https://github.com/settings/tokens) ein neues Token mit folgenden Berechtigungen:

   * `repo`
   * `workflow`

2. Gehe in dein Repository > **Settings > Secrets and variables > Actions** > **New repository secret**

3. Füge dort das Secret mit folgendem Namen hinzu:

   ```
   Name: GH_PAT
   Value: <dein GitHub Token>
   ```

---

## 🔧 `vite.config.ts`

In der Datei [`vite.config.ts`](../blob/main/vite.config.ts) wird der Pfad für die GitHub Pages angepasst:

```ts
export default defineConfig({
  base: "/Event-WebApp/",
  // …
});
```

Wenn deine App direkt unter der Root-Domain liegt (z. B. `https://example.com/`), stelle sicher, dass `base` auf einfach nur `/` gesetzt ist:

```ts
base: "/"
```

---

## 📱 PWA-Konfiguration

In der Datei `manifest.webmanifest` findest du den Namen der App sowie weitere PWA-Metadaten:

```json
{
  "name": "Event App",
  "short_name": "Event",
  // …
}
```

Ändere `"name"` und `"short_name"` auf den gewünschten App-Namen.

---

## 🧾 HTML-Titel & FavIcon

### `index.html`

Passe den Titel der Seite direkt in der Datei [`index.html`](../blob/main/index.html) an:

```html
<title>Festival 2025</title>
```

### FavIcon austauschen

Ersetze das vorhandene Icon unter `public/favicon.ico` durch dein eigenes:

* Format: `.ico` oder `.png` (optional mehrere Größen)
* Alternativ kannst du auch in `index.html` eigene `<link rel="icon" href="...">` Tags setzen.
