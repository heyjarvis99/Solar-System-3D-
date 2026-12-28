# 3D Solar System Explorer — Live Space Edition

An interactive, browser-based 3D space explorer built with **Three.js**, procedural HTML5 Canvas textures, and the **Web Audio API**, designed to run smoothly without heavy procedural loops or external asset dependencies.

## Live Demo

[Open 3D Solar System Explorer](https://heyjarvis99.github.io/Solar-System-3D-/)

## Features

- **Celestial Bodies & Deep Space**: Explore the **Sun** (with subtle animated solar flare loop particles), all **8 planets** (*Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus, Neptune*) with moons, planetary rings, atmospheric glow halos, an asteroid belt, a starfield, and the **Gargantua** black hole with accretion disks.
- **Spacecraft, Rockets & Live Telemetry**:
  - **Orbiting Satellites**: *ISS-Relay* (LEO), *ComSat-1* (GEO), *Mars Orbiter*, *Juno-X*, and *Cassini-II* with inclined orbit rings and blinking beacons.
  - **Interplanetary Craft**: *Ares Transfer*, *Parker Probe*, and *Voyager-X* traveling along smooth trajectory curves.
  - **Earth-to-Orbit Launch (`Ares-IV Launch`)**: Watch liftoff, gravity turn, and orbit insertion around Earth—or trigger a fresh launch anytime with **Launch Rocket** and track live velocity, status, and altitude/distance telemetry.
- **Planet & Star Deep-Dive Inspector + 3D Layer Cutaway**:
  - Inspect surface/photosphere and core temperatures (°C / K), atmospheric composition, and pressure.
  - Toggle **Layer Cutaway** (globally or per body) to open a 3D cross-section and click any layer row (e.g., *Core*, *Mantle*, *Crust*, *Photosphere*, *Corona*) to highlight that specific layer in 3D.
- **Controls & Web Audio**:
  - Click any body, spacecraft, or use HUD focus buttons to track and zoom into views, or reset with **Overview**.
  - Toggle **Labels**, **Orbits/Paths**, **Layer Cutaway**, **Pause/Resume**, adjust simulation speed from `0.1x` to `5.0x`, and toggle **Sound: On/Off** for ambient space hum and dynamic rocket thrust audio.

## Run Locally

Open `index.html` in a modern WebGL-enabled browser (such as Google Chrome), or serve the folder locally:

```bash
python3 -m http.server 8000
