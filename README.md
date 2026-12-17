# 3D Tools

Small tools for preparing models for 3D printing. Each tool is a single, self-contained HTML file with no
dependencies and no server: download it and open it in a modern browser (Chrome, Edge or Firefox). Your files
never leave your computer.

Open [`index.html`](index.html) for the list of tools.

## Tools

### Mouse Ears

[`MouseEars.html`](MouseEars.html) adds *mouse ears* (thin discs on the first layer) to the corners of a
model to help keep them from lifting and warping.

1. **Load an STL** by dragging it onto the page or clicking *Choose file…* (binary and ASCII STL are supported).
2. **Rotate tool**: click any flat surface to lay it on the bed. Everything on the same plane becomes part of the
   bottom layer. *Undo rotation* and *Reset to original* are available.
3. **Mouse ears tool**: the corners of the bottom layer are marked (green for outer corners, purple for inner
   corners). Click a marker to add an ear, or click it again to remove it. *Add to all outer corners* places
   ears on every outer corner at once.
4. **Export STL…** saves the model in its current orientation, merged with the ears into one solid using a
   boolean union.

#### Settings

| Setting | Default | Description |
|---|---|---|
| Placement | Outside the corner | Put the disc outside the corner and connect it with a bridge, or center it on the corner |
| Radius | 10 mm | Disc radius |
| Height | 0.2 mm | Height of the disc and the bridge |
| Gap to corner | 0.5 mm | Distance from the corner to the nearest edge of the disc (outside placement only) |
| Bridge width | 1.2 mm | Width of the strip that connects the disc to the corner (outside placement only) |
| Cylinder segments | 64 | Number of sides used to approximate the disc |
| Min. corner angle | 30° | How much the outline must turn at a vertex for it to count as a corner |
| Bottom layer tolerance | 0.01 mm | How close to the bed a face must be to count as part of the bottom layer |
| Mark inner corners | On | Also mark concave corners |

Settings are remembered between sessions.

#### View controls

- Left-drag: rotate the view
- Right-drag, middle-drag or Shift+drag: pan
- Mouse wheel: zoom
- *Iso / Top / Bottom / Front / Fit* buttons for preset views

#### Notes

- The boolean union expects the input to be a closed, valid solid. Models with holes or self-intersections may
  not merge cleanly near the ears.
- Rounded corners made of many small facets are not marked by default; lower *Min. corner angle* to include them.
- Changing the orientation removes any ears already placed.
