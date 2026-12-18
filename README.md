# Grandmaster Chess 3D — LEONILO R GALO™

Installable **3D Chess Progressive Web App (PWA)** designed for Android/mobile and desktop, built for **GitHub Pages** with **real-time worldwide online multiplayer & global country rankings** powered by Firebase Realtime Database.

## Included Files
- `index.html` — Complete self-contained 3D chess game (Three.js, full FIDE rules, fixed camera, mobile bottom dock, login & level progress, country rankings, offline/online modes, synthesized audio, PGN export)
- `firebase-config.js` — Plug-and-play global server config (paste your Firebase credentials here)
- `database.rules.json` — Security rules for Firebase Realtime Database
- `manifest.json` — Android/Chrome installable PWA manifest
- `sw.js` — Offline-first service worker (caches app + Three.js for offline play)
- `icons/icon-192.png` & `icons/icon-512.png` — Gold & obsidian app icons
- `.nojekyll` — Ensures GitHub Pages serves all files cleanly
- `LICENSE` — Trademark & copyright notice for **LEONILO R GALO™**

## Enable Worldwide Online Play & Global Rankings (Free, ~2 Minutes)
1. Go to [Firebase Console](https://console.firebase.google.com/) and create a free project.
2. Open **Build → Realtime Database → Create Database** (copy your `https://...firebaseio.com` URL).
3. In the **Rules** tab, paste the contents of `database.rules.json` and click **Publish**.
4. Open `firebase-config.js` and paste your `databaseURL` (or paste it directly inside the game's **Online → Global Online Server** box!).
5. Upload all files to your GitHub repository and enable **Settings → Pages → Deploy from a branch (`main` / root)**.

## Install on Android
Open your live GitHub Pages link in Chrome on Android, tap `⋮` → **Install app** / **Add to Home screen**. It works **both offline (local PvP / AI)** and **online worldwide** (global rooms, quick matchmaking, and live country rankings).

---
**Trademark:** LEONILO R GALO™
