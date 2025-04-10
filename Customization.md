# Customizing the WebApp

This page describes how to make basic customizations to the event WebApp, such as colors, title, PWA name, and deployment settings.

## 🎨 Design, Color Theme & Dark Mode

`base.css`

Global styling is managed via the file [`src/assets/base.css`](../blob/main/src/assets/base.css). You can change the base colors here.
The color values for light and dark mode are defined using CSS variables, which you can find in `base.css`, for example:

```css
:root {
  --color-primary: #2196f3;
  --color-background: #ffffff;
  /* more colors … */
}

.dark {
  :root {
    --color-background: #121212;
    /* dark mode colors … */
  }
}
```

Adjust the color variables here to match your desired design.

---

## 🚀 Deployment to GitHub Pages

For the automated deployment workflow via GitHub Actions, a **GitHub Token** is required as a secret.

### GitHub Token (`GH_PAT`)

1. Create a new token under [Developer Settings > Personal Access Tokens](https://github.com/settings/tokens) with the following permissions:

   * `repo`
   * `workflow`

2. Go to your repository > **Settings > Secrets and variables > Actions** > **New repository secret**

3. Add the secret with the following name:

   ```
   Name: GH_PAT
   Value: <your GitHub token>
   ```

---

## 🔧 `vite.config.ts`

In the file [`vite.config.ts`](../blob/main/vite.config.ts), adjust the base path for GitHub Pages:

```ts
export default defineConfig({
  base: "/Event-WebApp/",
  // …
});
```

If your app is served from the root domain (e.g. `https://example.com/`), make sure to set `base` to just `/`:

```ts
base: "/"
```

---

## 📱 PWA Configuration

In the `manifest.webmanifest` file, you’ll find the app’s name and other PWA metadata:

```json
{
  "name": "Event App",
  "short_name": "Event",
  // …
}
```

Change `"name"` and `"short_name"` to your desired app name.

---

## 🧾 HTML Title & FavIcon

### `index.html`

Change the page title directly in the [`index.html`](../blob/main/index.html) file:

```html
<title>Festival 2025</title>
```

### Replacing the FavIcon

Replace the existing icon at `public/favicon.ico` with your own:

* Format: `.ico` or `.png` (optionally in multiple sizes)
* Alternatively, you can define your own `<link rel="icon" href="...">` tags in `index.html`.
