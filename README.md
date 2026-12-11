# PAFTS: Please Aim For Team Sake

A browser aim trainer for tactical shooters. No install, no build step: it's one `index.html` (all game code inline) plus `css/style.css`, with Three.js loaded from a CDN. It runs on GitHub Pages as-is, and you can also just double-click `index.html` (needs an internet connection for Three.js).

## Drills

| Drill | Type | What it trains |
| --- | --- | --- |
| **Team Grid** | Flick | Three of nine cells lit at once. Speed plus a streak bonus. |
| **Pixel Peek** | Precision | One tiny target at a time. Faster kills score more. |
| **Reset & Flick** | Flick | Centre, wide flick, back to centre. First-shot flick speed. |
| **Strafe Check** | Tracking | Hold fire on an ADAD-strafing bot. Head time scores double. |
| **Hold the Angle** | Reflex | Bots swing off cover. Kill them before they shoot you. 20 peeks. |
| **Range Clutch** | Multi-target | Waves of five bots. Headshots kill in one tap, body shots take four. |

Each run ends with a score, a rank (from *Bot Food* to *Team Sake: Saved*), detailed stats and your personal best. Bests are kept in the browser's `localStorage`.

## Your real sensitivity

In **Settings**, choose the game your sensitivity comes from (Valorant, CS2/Apex, Overwatch 2, or raw degrees per count), then enter your sens and DPI. PAFTS uses that game's degrees-per-count, so the same number feels the same here. It also shows your cm/360 and the equivalent sens in the other games. Horizontal FOV defaults to 103°.

**Raw input** (on by default) reads mouse counts directly in Chrome and Edge. If your browser doesn't support it, PAFTS falls back to OS input. In that case, keep Windows pointer speed at 6/11 and turn off "Enhance pointer precision".

The crosshair settings cover color, line length, thickness, gap, opacity, center dot and outline.

## Controls

- **Click a drill** to lock the mouse and start
- **Left mouse** to shoot (hold it in Strafe Check)
- **Esc** to pause
- **R** to restart, **Enter** to retry from the results screen

## Hosting on GitHub Pages

1. Create a new GitHub repository, for example `pafts`.
2. Put the contents of this folder at the root of that repository: `index.html`, `css/`, `.nojekyll`, `README.md`.
3. Push to the `main` branch.
4. On GitHub, open **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, then pick `main` and `/ (root)`. Save.
5. After a minute the game is live at `https://<your-username>.github.io/pafts/`.

All paths are relative, so it works from a project subpath like `/pafts/`.

## Running locally

Double-click `index.html`, or serve the folder with any static server:

```
python -m http.server 8000
```

Then open http://localhost:8000.

## Credits

Built with [Three.js](https://threejs.org) and the Chakra Petch font. All sounds are generated in the browser with Web Audio.

PAFTS is a fan-made practice tool. It is not affiliated with or endorsed by Riot Games or any other game publisher.
