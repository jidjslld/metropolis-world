# Metropolis World · 都市世界

A browser-based 3D city-building and management prototype.

## Play locally

Open the repository folder in a terminal and run:

```bash
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

The game uses ES modules and a Three.js import map from jsDelivr, so run it through a local HTTP server rather than opening the HTML file directly.

## Current playable systems

- 3D city view with orbit, pan, and zoom controls.
- Editable grid with roads, residential, commercial, industrial, and park tiles.
- Building costs, city treasury, monthly income, population, and happiness.
- Pause/resume simulation, demolition, and city reset.
- City Governance Center with power, water, healthcare, education, and safety investments.
- Tax-rate policy and research unlocks.
- Development goals and city score/level.
- Browser autosave for city layout and governance progress.
- JSON city save export/import for moving a city between browsers.

## Controls

- Select a construction tool, then click an empty grid tile.
- Left mouse: pan the camera / click a tile to build.
- Right mouse: rotate the camera.
- Mouse wheel: zoom.
- Use **Ⅱ Pause** to stop/resume the city simulation.
- Open **⚙ City Governance** to invest in services, change tax policy, and research technologies.

## Technology

- Three.js 0.160.0 via jsDelivr
- Native JavaScript ES modules
- No build step or backend required for the current prototype

## Current milestone and known limitations

The current milestone is a playable single-city prototype. Governance purchases and tax settlements share the same city treasury; save export/import also reads and restores that treasury. The treasury integration was repaired so service purchases and monthly governance settlements no longer attempt to mutate the currency-formatting function.

The simulation is still intentionally lightweight. Buildings are procedural placeholder models. Full road-network pathfinding, traffic simulation, utility-network topology, zoning growth, service coverage radii, multi-city saves, cloud synchronization, and a production Electron package remain future milestones.
