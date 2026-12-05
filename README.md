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
the required glyphs lit together for three seconds to stabilize the portal.

Watch the tide: calcifying gates can close conductive rails and push back
nodes caught in their path. Pearl nodes insulate neighboring charges. Complete
each puzzle to unlock the next level. Progress and the audio preference are
saved in your browser.

## Controls

| Action | Keyboard | On-screen control |
| --- | --- | --- |
| Select a ring | `1`-`4` | Hover over or drag a ring |
| Rotate selected ring | `Left` / `Right` or `Q` / `E` | Drag a ring |
| Undo the last turn | `Z` | Undo button |
| Reset the puzzle | `R` | Reset button |
| Pause or resume | `P` or `Esc` | Pause button |
| Toggle audio | - | Audio button |

Available ring numbers depend on the current level.

## Campaign

The five tides introduce larger planispheres, additional nodes, pearl
insulators, and faster or slower tide cycles:

1. Pelagic Primer
2. Pearl Passage
3. The Green Meridian
4. Limestone Choir
5. Aurora Deep

## Features

- Responsive Canvas rendering with animated stone rings and a celestial bezel.
- Drag and keyboard ring rotation with snapping and momentum.
- Conductive rails, charged nodes, collisions, and current-driven movement.
- Calcifying tide gates, a tide gauge, and proximity warnings.
- Constellation circuits, a stabilizing sky portal, and a victory sequence.
- Procedural Web Audio effects, ambient reef animation, and mute controls.
- Campaign progress saved locally in the browser.
