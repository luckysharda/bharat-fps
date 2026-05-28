# ASTRA · The Asura Wars

A stylised 3D first-person shooter built with **Three.js** in a **single HTML file** — themed around Indian mythology. Defend the temple of Surya Mandir, wield the divine *Astras*, and cleanse endless waves (*lehars*) of Asuras.

![status](https://img.shields.io/badge/engine-three.js-orange) ![status](https://img.shields.io/badge/build-single--file-blueviolet)

## Play

Just open `index.html` in a modern browser (Chrome/Edge/Firefox). No build step, no dependencies to install — Three.js loads from a CDN.

> Tip: click the canvas to lock the mouse. Press `Esc` to release it.

Or serve it locally:

```bash
python3 -m http.server 8137
# then visit http://localhost:8137
```

## Controls

| Action | Key |
| --- | --- |
| Move | `W` `A` `S` `D` |
| Aim | Mouse |
| Fire | Left Click |
| Sprint | `Shift` |
| Jump | `Space` |
| Reload | `R` |
| Switch Astra | `1` `2` `3` |

## Divine Weapons (Astras)

- **Trishul Blaster** — fast auto-fire trident bolts, infinite energy.
- **Agneya · Fire Bow** — a fiery spread shotgun for close-quarter swarms.
- **Vajra · Thunderbolt** — Indra's piercing railgun; punches through ranks of enemies.

## Blessings (Powerups)

Asuras may drop divine blessings when slain:

- **Amrit** — restores health
- **Kavach** — energy shield
- **Gati** — rapid fire
- **Shakti** — double damage
- **Vayu** — swiftness
- **Brahmastra** — screen-clearing celestial nuke

## Enemies (Asuras)

Grunts, fast **Flyers**, heavy **Brutes**, and a towering three-eyed **Boss** every 5th wave.

## Features

- Procedurally generated rangoli floor, mandala medallion, sandstone temple walls
- Ornate carved pillars, a central shikhara shrine, and brass diyas (oil lamps)
- Dynamic lighting, soft shadows, ACES filmic tone mapping, particle bursts, hit markers, combo system
- Endless escalating waves with health regen between rounds

## Tech

- [Three.js](https://threejs.org/) `0.160.0` via ES module import map
- Pure procedural geometry & canvas textures — zero external assets
- Single self-contained `index.html`

---

*ॐ · Tamaso mā jyotirgamaya — Lead me from darkness to light.*
