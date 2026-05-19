# Maps & Modding

This page describes common map hazards, conventions, and a short guide for creating/adding custom maps.

Common hazard & environment names (class references)
- Platform / moving platforms — stage geometry
- `PiranhaHazard` — water hazard that damages players
- `WindVent` — area that applies upward/lateral force
- `SwingingVine` — moving traversal / hazard
- `FrostbiteSnowbank` — snow/ice effects, traction change
- `DockShipBomb` — explosive element altering geometry

Map authoring tips
- Include spawn points and hazard markers.
- Test maps in the Tower Defense and Tournament modes for balancing.
- Use clear naming for hazards and make sure hazards have safe respawn or reset logic.

Loading & share
- The game loads built-in maps; custom map support will depend on the map parsing/loader used by the project — inspect map loading code to match expected file format if adding maps.
- Share custom maps by including them in a `maps/` folder and referencing them in the map list loader if you’re making a developer build.

Return to [Home](https://github.com/Caleb-Guyer/BirdFight3/wiki/Home)