# Falcon Robotics VR Field (FRC 5434)

A walkable, full-size FRC field for the Meta Quest, running in the headset's web browser (WebXR). No app install or developer mode needed.

**Open it:** in **Meta Quest Browser**, go to https://jasonengbrecht.github.io/falcon-vr-field/ and press **Enter VR**. It also works in a desktop browser (drag to orbit, scroll to zoom, viewpoint buttons top-left).

## Quest controls

| Control | Action |
|---|---|
| Left stick (hold left grip = faster) | Walk |
| Right stick left/right | Snap turn 30° |
| Hold right trigger, aim, release | Teleport |
| A | Next viewpoint (6 driver stations, field center, overview) |
| B | Robot-eye height (~22 in) / standing |
| X | Tabletop model / full scale |
| Y | Hide / show game pieces |

Real walking works too. Set a roomscale boundary first.

## Files

- `index.html` is the viewer (three.js, loaded from a CDN).
- `field.json` holds the field name, model file and driver-station positions (AdvantageScope coordinates, meters).
- `field2026_quest.glb` is the 2026 REBUILT field. It comes from AdvantageScope's field model (FRC 6328) and was simplified for the Quest.

## Updating to a new season

1. Get the new field model (AdvantageScope `Field3d_<year>...zip` release, or FIRST's field CAD converted to GLB).
2. Shrink it: `node optimize.mjs model.glb field<year>_quest.glb 0.05 0.15 0.012` (script kept in the team's Claude Research `vr-field/tools` folder).
3. Update `field.json` (name, model, driverStations from AdvantageScope's `config.json`), then commit. The URL stays the same.
