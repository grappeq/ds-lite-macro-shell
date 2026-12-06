# Lens models

Models and drawings of the acrylic screen lens and a frame. The lens that was cut was machined from 2 mm cast acrylic, from the drawings here. Its toolpaths were made in a private CAM tool and are not published; the last section says how it was cut.

All sizes below were measured from the files, in mm.

## Which faceplate it fits

Both. The lens recess (70.0 × 54.5, 1.0 deep) and the window (63.0 × 48.0) are the same in faceplate v11 and v12; v12 only makes the ledge under the lens thicker, downwards.

| | Lens | Faceplate | Gap |
|---|---|---|---|
| Flange in the recess | 69.4 × 54.4 | 70.0 × 54.5 | 0.3 a side in X, 0.05 a side in Y |
| Centre block in the window | 62.8 × 47.8 | 63.0 × 48.0 | 0.1 a side |
| Height above the ledge | 1.0 (flange 0.5 + block 0.5 above it) | recess 1.0 deep | flush with the face |
| Block below the ledge's top | 1.0 | ledge 0.30 (v11) or 0.65 (v12) thick | stands 0.70 (v11) or 0.35 (v12) below the ledge |

The frame fills the 0.5 step round the block, on top of the flange.

## How it is fitted

- **Lens:** held on the faceplate's ledge with double-sided tape.
- **Frame:** cut from 0.5 brass and glued to the lens with CA glue.
- **Lens and screen:** by the models, the block's underside sits 0.15 lower than the measured top of the LCD (2.6 above the board face), in v11 and v12 alike. On the finished console the lens does touch the screen, without harm. If you want a gap, make the block's lower part thinner.

## Files

| File | What it holds |
|---|---|
| `Lens.stl` | The lens as a solid, 69.4 × 54.4 × 2.0. A centre block 62.8 × 47.8 (R1.0 corners) runs through the full 2.0 thickness. A flange 69.4 × 54.4 (R2.3 corners), 0.5 thick, runs round it, from 1.0 to 1.5 above the bottom face. So the block stands 1.0 below the flange and 0.5 above it |
| `Frame.stl` | A flat ring, 69.4 × 54.4 outside (R2.3 corners), 0.5 thick, with an opening 63.0 × 48.0 (R1.1 corners) |
| `Lens sketch.dxf` | A 2D drawing in mm: four closed rounded rectangles, all centred on the origin (sizes below) |
| `Lens with pin holes.dxf` | The same four outlines, plus four Ø4.1 circles at X −47.8 and 129.2, Y ±21.75. The circles are 177 apart in X and 43.5 in Y. This is the drawing the lens was cut from, on a 200 × 100 × 2.0 sheet |

## Outlines in the drawings

| Outline | Corners | Also found in |
|---|---|---|
| 62.8 × 47.8 | R1.0 | `Lens.stl`, the centre block |
| 63.0 × 48.0 | R1.1 | `Frame.stl`, the opening |
| 68.8 × 53.8 | R2.0 | neither STL |
| 69.4 × 54.4 | R2.3 | `Lens.stl`, the flange; `Frame.stl`, the outside |

The corners are drawn as polyline arcs (bulges).

## How it was cut

Two setups, flipped on the four pin holes:

- **Setup 1, bottom face up:** the four pin holes, cut through, and a 1.0-deep step round the 62.8 × 47.8 outline.
- **Setup 2, top face up:** a 0.5-deep step round the 62.8 × 47.8 outline, out past the 69.4 × 54.4 outline, then the 69.4 × 54.4 outline cut free, with tabs.

Both use one tool, a Ø2 single-flute upcut end mill.
