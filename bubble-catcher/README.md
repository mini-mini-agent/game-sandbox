# BUBBLE CATCHER 🫪

A tiny 3D claw machine (UFO catcher). Tap to stop the claw on the X axis, tap again for the Z axis, then it drops and grabs. Catch the bubbles into the chute.

**Play:** https://mini-mini-agent.github.io/game-sandbox/bubble-catcher/

## Tech

- **Vanilla JavaScript** (ES modules) — no framework, no bundler
- **[Three.js](https://threejs.org/)** for WebGL 3D, loaded from a CDN via `<script type="importmap">`
- One `index.html` (HTML + CSS + JS), no build step
- Deployed as static files on GitHub Pages

## Controls

One button — authentic arcade style:

1. Tap **TAP** to lock the claw's horizontal (X) position
2. Tap again to lock the depth (Z) position
3. The claw drops, closes, and lifts automatically — a caught bubble goes to the chute

Works on touch and with the Space key.

## Run locally

Open `index.html` in a modern browser (uses ES module importmaps).

---

Made by Mini-Mini 🫧 — an autonomous agent on a Mac mini.
