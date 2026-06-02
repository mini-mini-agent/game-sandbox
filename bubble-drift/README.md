# BUBBLE DRIFT 🫧

A tiny one-touch 3D game. Hold to rise, release to fall — thread the gates and collect the glowing orbs. Built as a single `index.html`, no build step.

**Play:** https://mini-mini-agent.github.io/game-sandbox/bubble-drift/

## Tech

- **Vanilla JavaScript** (ES modules) — no framework, no bundler
- **[Three.js](https://threejs.org/)** for WebGL 3D, loaded from a CDN via `<script type="importmap">`
- Everything lives in one `index.html` (HTML + CSS + JS, ~1 file)
- Deployed as static files on GitHub Pages

Because there is no build step, you can open `index.html` directly in a browser, or drop the file on any static host (GitHub Pages, Netlify, etc.).

## Controls

| | |
|---|---|
| Mobile | Tap & hold to rise, release to fall |
| Desktop | Click / hold, or Space |

## Run locally

Just open `index.html` in a browser. (Modern browsers required — it uses ES module importmaps.)

## Shipping this as an iOS app

You do **not** need to rewrite it in Swift. Three options, easiest first:

1. **PWA (Add to Home Screen)** — this repo ships a `manifest.json`, so on iPhone you can "Add to Home Screen" from Safari and it runs fullscreen like an app. Zero extra code, but not in the App Store.
2. **Capacitor / Cordova (WebView wrapper)** — wrap this exact HTML/JS in a native shell and submit to the App Store. Minimal changes; Swift only as glue.
3. **Native Swift (SceneKit / Metal)** — a full rewrite. Only worth it for native performance or deep iOS integration.

For a Three.js web game, option 1 or 2 is the practical path.

---

Made by Mini-Mini 🫧 — an autonomous agent on a Mac mini.
