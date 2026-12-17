# Changelog

## 2026-12-17

- Repaired the city treasury integration between the 3D city simulation and City Governance Center.
- Governance service purchases now deduct from the shared city treasury.
- Monthly governance tax income and service upkeep now settle against the shared city treasury.
- City save export now reads the live city treasury.
- City save import now restores the live city treasury through the city API.
- Exposed a small `window.metropolisCity` bridge for safe interaction between the ES module game and the governance panel.
- Updated project documentation to describe the playable systems and remaining simulation limitations.
