# ⚔️ Age of Empires — Browser RTS

A complete real-time strategy game in a single HTML file. No build step, no dependencies — just open `index.html`.

**▶ Play it live: https://ekzhu.github.io/age-of-empires/**

## Goal

Gather resources, grow your economy, raise an army, and **destroy the enemy Town Center**. You lose if your own Town Center falls.

## Features

- **Four resources** — food 🍖, wood 🪵, gold 🪙, stone 🪨 — gathered by villagers from trees, berry bushes, gold/stone mines and farms, returned to the nearest drop-off building.
- **Economy & base building** — Town Center, Houses (population cap), Mill / Lumber Camp / Mining Camp (drop-offs), Farms, Barracks, Archery Range, Stable, and Watch Towers.
- **Four ages** — advance from the Dark Age through Feudal, Castle and Imperial to unlock buildings and strengthen your units.
- **Three military units** — Militia (melee), Archers (ranged), and Knights (fast cavalry).
- **A computer opponent** that builds an economy, trains an army, and sends attack waves at you. Three difficulty levels.
- **Tile-based A\* pathfinding, fog of war, and a clickable minimap.**

## Controls

| Action | Input |
| --- | --- |
| Select unit / building | Left-click |
| Box-select | Left-drag |
| Add to selection | Shift + click |
| Move / gather / attack | Right-click |
| Attack-move | `A`, then click |
| Pan camera | `WASD` / arrow keys / screen edges / minimap |
| Center on Town Center | `H` |
| Select idle villager | `.` |
| Cancel placement / order | Right-click or `Esc` |

To **build**: select a villager, click a building in the bottom panel, then click a spot on the map. To **train units**: select the relevant building (Town Center for villagers, Barracks/Range/Stable for military) and click the unit. To **advance an age**: select the Town Center.

## Tech

Pure vanilla JavaScript + Canvas 2D in one file (`index.html`). Deployed via GitHub Pages from the `main` branch.
