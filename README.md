# Cobalt Planisphere

**The Atoll Current** is a browser-based puzzle game set in a deep-sea
observatory. Rotate the ancient rings to connect living coral rails, guide
charged polyps, and restore the constellations.

## Play

Open `index.html` in a modern web browser. The game is a self-contained HTML
page; no installation, build step, or server is required.

Choose an unlocked tide and select **Awaken Reef**. Rotate rings to align their
slots and connect matching rail endpoints. Guide the cyan and magenta nodes
to form opposite-charge circuits. Circuits illuminate celestial glyphs; keep
the required constellation lit until the portal stabilizes.

Watch the tide: calcifying gates can close conductive rails and push back
nodes caught in their path. Pearl nodes insulate neighboring charges. Complete
each puzzle to unlock the next level. Later tides add tremors, ore
falls, parasite interference, tighter timing, and multi-stage constellations.
Degauss with **D** to clear parasites. Level 10 records the run score, maximum
combo, best time, and clear badge in your browser.

## Controls

| Action | Keyboard | On-screen control |
| --- | --- | --- |
| Select a ring | `1`-`4` | Hover over or drag a ring |
| Rotate selected ring | `Left` / `Right` or `Q` / `E` | Drag a ring |
| Cycle selected ring | `Space` | - |
| Undo the last turn | `Z` | Undo button |
| Reset the puzzle | `R` | Reset button |
| Pause or resume | `P` or `Esc` | Pause button |
| Degauss parasites | `D` | Degauss button |
| Toggle audio | - | Audio button |

Available ring numbers depend on the current level.

## Campaign

The ten tides introduce larger planispheres, multi-ring harmonics, tighter
alignment windows, and increasingly demanding hazards:

1. Shallow Cobalt Vein
2. Pearl Passage
3. The Green Meridian
4. Harmonic Fault Line
5. Aurora Deep
6. Tectonic Crust
7. Core Interference
8. Parasite Convergence
9. Deep-Crust Overload
10. Deep-Crust Core Rift

## Features

- Responsive Canvas rendering with animated stone rings and a celestial bezel.
- Drag and keyboard ring rotation with snapping and momentum.
- Conductive rails, charged nodes, collisions, and current-driven movement.
- Calcifying tide gates, a tide gauge, and proximity warnings.
- Multi-stage constellations, a stabilizing sky portal, and a Level 10 finale.
- Procedural Web Audio effects, ambient reef animation, and mute controls.
- Campaign progress, audio preference, and run summary saved in the browser.
