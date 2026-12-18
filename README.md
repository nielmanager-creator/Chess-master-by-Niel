# Grandmaster Chess 3D — LEONILO R GALO™

Installable **3D Chess Progressive Web App (PWA)** designed for Android/mobile and desktop, built for instant deployment on **GitHub Pages**.

## Included Files
- `index.html` — Complete self-contained 3D chess game (Three.js, full FIDE rules, fixed camera, mobile bottom dock, login & level progress, country rankings, offline/online modes, synthesized audio, PGN export)
- `manifest.json` — Android/Chrome installable PWA manifest
- `sw.js` — Offline-first service worker (caches app + Three.js for offline play)
- `icons/icon-192.png` & `icons/icon-512.png` — Gold & obsidian app icons
- `.nojekyll` — Ensures GitHub Pages serves all files cleanly
- `LICENSE` — Trademark & copyright notice for **LEONILO R GALO™**

## How to Publish & Install on GitHub Pages
1. Create a new public repository on GitHub (for example, `grandmaster-chess-3d`).
2. Extract this zip and upload **all files** (keeping the `icons/` folder) to the root of the repository.
3. Go to **Settings → Pages → Build and deployment**.
4. Under **Source**, choose **Deploy from a branch**, select **main** and **/ (root)**, then click **Save**.
5. Wait ~1 minute and open your live link (`https://<your-username>.github.io/<repo-name>/`).
6. On **Android Chrome**, tap the menu (`⋮`) → **Install app** / **Add to Home screen**. It now launches fullscreen and works **offline**!

## Build an Android APK (Optional)
Once your GitHub Pages URL is live, paste it into **PWABuilder** (`https://www.pwabuilder.com/`) to package it directly as an installable Android `.apk` / `.aab` file.

---
**Trademark:** LEONILO R GALO™
