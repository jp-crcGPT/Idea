# Idea Loop (80/20 Idea Tracker PWA)

Minimal mobile-first PWA backed by Google Sheets via Apps Script. Enforces a **max 2 Active ideas** limit and 10-second 1-line progress logging.

## Files Included
* **Upload to GitHub Pages repo root:** `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`
* **Paste into Google Apps Script:** `Code.gs` *(do not upload your real passphrase to a public GitHub repo)*

## 4-Step Setup
1. **Google Sheet Backend:** Open a blank Google Sheet -> **Extensions -> Apps Script** -> paste `Code.gs` -> change `SECRET` to your passphrase -> **Deploy -> New deployment -> Web app** (`Execute as: Me`, `Who has access: Anyone`). Copy the `/exec` URL.
2. **GitHub Pages:** Upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png` to your repo root -> **Settings -> Pages -> Deploy from branch (`main` / `root`)**.
3. **Connect:** Open your live GitHub Pages URL -> tap **⚙** -> paste the `/exec` URL and your `SECRET` -> **Save & Sync** (tabs `Ideas` and `Notes` auto-create on first run).
4. **Install on Android Chrome:** Open Chrome menu (**⋮**) -> **Add to Home screen -> Install** (or use **Install App** inside **⚙** when available).
