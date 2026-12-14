# ❄ Lithophane Ornament Maker

Turn a photo into a round, backlit Christmas-tree ornament — ready to 3D print as an `.stl`.

A lithophane maps **image brightness to material thickness**: dark areas print thick and block
light, bright areas print thin and glow. Backlit by tree lights, the image appears.

## Use it

It's a single self-contained page — no install, no build step.

1. Open `index.html` in a browser (Chrome/Edge/Firefox/Safari). *An internet connection is needed
   the first time, as the 3D preview loads Three.js from a CDN; the STL export itself is fully local.*
2. Click the drop zone (or drag an image in).
3. Tune the controls and watch the live 3D preview.
4. Click **Download STL**.

### Controls

| Control | What it does |
|---|---|
| **Diameter** | Ornament size, 30–120 mm. |
| **Min / Max thick** | Thinnest (brightest) and thickest (darkest) wall. Wider range = more contrast. |
| **Rim width** | Solid border frame around the disc for strength. |
| **Contrast (γ)** | Gamma curve on brightness. <1 brightens midtones, >1 deepens them. |
| **Detail** | Mesh resolution (Low / Medium / High). Higher = sharper, bigger file. |
| **Caption** | Up to 12 characters rendered into the lower photo (dark text with a white halo, so it stays legible on any background). It's part of the lithophane — it shows when backlit. |
| **Invert** | Swap light/dark (use for negatives or dark backgrounds). |
| **Hanging hoop** | Toggle the bail at the top. Capped so it's never deeper than the rim. |
| **Display stand** | Enables a second **Download Stand** button — a separate tapered-plinth base (sloped sides), sized to the current diameter and thickness, that the disc drops into so it stands upright. |
| **Stand slot fit** | Slot clearance added to the disc thickness, 0.1–1.0 mm (default 0.4). Lower = tighter grip; raise it if the disc won't seat, lower it if it's wobbly. Tune to your printer. |
| **Stand lean** | Backward lean of the stand, 0–20° (default 9). The base stays flat; the slot tilts so the disc leans back. |
| **Stand text** | Up to 16 characters embossed (raised) on the sloped front face of the stand — a name, date, or message. |
| **Backlit preview** | Simulate the lit-up look in the viewer. |

Portraits and high-contrast photos work best. Busy, low-contrast images turn to mush.

## Printing

Lithophanes live or die on **layer height** and **light** — not speed.

### Slicer settings

- **Material:** white or natural PLA. It diffuses light evenly. Avoid dark or heavily-tinted
  filament — it blocks the glow.
- **Layer height:** **0.08–0.12 mm**. This is the single biggest quality factor. Thinner = finer
  tonal gradients.
- **Line width:** ~0.4 mm (standard 0.4 mm nozzle is fine).
- **Infill:** **100%**. Any gaps show up as light/dark patches when backlit.
- **Walls / top-bottom:** maximise — with 100% infill this is moot, but set 4+ walls to be safe.
- **Supports:** **none needed.** The back is flat and the hoop is coplanar with the disc.
- **Orientation:** print **flat, face up** (image surface up, flat back on the bed). The relief is
  on the top face; the rim gives a clean first layer.
- **Speed:** slow down (~30–40 mm/s) for crisp detail; cooling fan on.

### The slicer "unions" the parts

The hoop overlaps the rim as a separate shell — Cura, PrusaSlicer, and Bambu Studio all merge
overlapping solids automatically, so it prints as one piece. If your slicer flags the mesh, run its
**Fix / repair model** option once.

### After printing

- Thread a ribbon, ornament hook, or fishing line through the hoop. The hole faces forward, so it
  hangs with the image toward the viewer.
- Hang it **near, not touching**, the tree lights. LED fairy lights are ideal — low heat, even glow.
  Keep PLA away from hot incandescent bulbs (it softens around 60 °C).
- **With the stand:** the stand is a **separate STL**. Print it on its own — it's already oriented
  base-down, so it needs no supports; normal 0.2 mm layers and ~15–20% infill are fine. Print the
  ornament flat as above, then drop the disc into the slot (clearance is set by the **Stand slot fit**
  slider, default 0.4 mm; the disc wedges on the two end corners and sits at the backward lean set by
  the **Stand lean** slider). Any **Stand text** prints as raised lettering on the front — no supports
  needed, it faces up-and-out. Sit the pair on a windowsill with
  daylight behind, or in front of an LED tealight, for the backlit glow.

## How it's built

- Round disc generated on a **radial grid**, so the edge is a true circle (not a jagged pixel mask),
  with a flat back, a solid rim, and a watertight side wall.
- Hoop is a torus coplanar with the disc, tube radius clamped to `maxThickness / 2` so it never
  protrudes past the faces.
- Binary STL written directly in-browser from the same triangle mesh used for the preview.

All geometry and STL generation is plain JavaScript in `index.html`; the only external dependency is
Three.js (loaded from a CDN) for the 3D viewer.

## License

MIT
