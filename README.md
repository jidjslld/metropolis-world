# Metropolis World · 都市世界

A browser-based 3D city-building and management prototype.

## Play locally

Open `index.html` through a local static web server (ES modules and the Three.js CDN import map are used). For example:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Current gameplay

- 3D isometric-style city view with orbit, pan and zoom controls.
- Build roads, residential, commercial and industrial blocks, and parks.
- Track population, city treasury, monthly income and happiness.
- Pause/resume the simulation, demolish tiles, or reset the starter city.
- City Governance Center: public-service investments, tax policy, research and development goals.
- City layout, treasury, population and simulation month autosave in the current browser's local storage.
- Governance services, tax policy and research progress are also saved locally.

## Controls

- Left mouse: pan the camera / click a tile to build.
- Right mouse: rotate the camera.
- Mouse wheel: zoom.
- Select a construction tool, then click an empty grid tile.

## Technology

- Three.js 0.160.0 (loaded from jsDelivr CDN)
- Native JavaScript ES modules
- No build step or backend required for the current prototype

## Notes

This is an evolving prototype, not yet a complete simulation. Buildings are currently represented by lightweight procedural 3D models. Governance progress is stored locally in the browser; cross-device cloud saves, full utility networks, traffic simulation, and deeper economic simulation are planned for later milestones.
