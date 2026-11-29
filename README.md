<div align="center">
  <h1>LAST STAND</h1>
  <p><strong>Hold the line at Outpost Kilo.</strong></p>
  <p><a href="https://royprahllad3-glitch.github.io/battle-arina/"><strong>Play the live game</strong></a></p>
</div>

![A gameplay screenshot of LAST STAND, showing the battlefield, soldiers, and combat HUD](assets/last-stand-preview.png)

**LAST STAND** is a top-down battlefield survival game built with JavaScript and Three.js. Fight through incoming enemy waves, use the terrain for cover, and see how long you can hold the outpost.

## Features

- Fast, wave-based arena combat with enemy soldiers and incoming fire
- Tactical battlefield with cover, textured terrain, and atmospheric effects
- Animated soldiers, muzzle flashes, tracers, hit effects, and screen feedback
- Rifle ammo, reloading, health, sprinting, and a persistent best score
- Procedural sound effects with a mute control

## Controls

| Input | Action |
| --- | --- |
| **W A S D** | Move |
| **Mouse** | Aim |
| **Click / hold** | Fire |
| **R** | Reload |
| **Shift** | Sprint |
| **Esc** | Pause or resume |

## Run locally

The game is a static site with no build step. Serve the project folder over HTTP:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). The game loads Three.js 0.180.0 from jsDelivr, so an internet connection is needed.
