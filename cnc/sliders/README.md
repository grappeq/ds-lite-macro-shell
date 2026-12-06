# Brass sliders: as cut

The volume and power sliders (v3, [`models/sliders/`](../../models/sliders/)) machined from brass. Both parts come from one bar, held in a vise, in two setups with a flip.

**Status:** machined. Both setups were cut on 2026-12-03 on a Makera Carvera Air, from a 6.00 mm brass bar in the 54 mm vise. Each part was held by 2 end tabs.

The toolpaths were made in a private CAM tool, not in Fusion. They are not published. The Fusion archive [`fusion/sliders-brass-cam.f3d`](fusion/sliders-brass-cam.f3d) holds the stock layout and the two setups, with no operations.

The cut went well and the parts fit.

## Stock and holding

- **Bought:**
  - 2 × CW614N (MO58, CuZn39Pb3) flat bar, 40 × 6 × 50: one for the parts, one spare (a second attempt, or brass test cuts).
  - 1 × 50 × 10 × 50, a backup in case the 6 mm bars came in too thin.
- **Vise:** Xin Dian H54, self-centring, with 54 mm long jaws. The bar is clamped across its 40 width, its long edges on the jaw steps, with air under the middle. The clamping range (8–55) is assumed from the model name.

- **Lead:** CW614N has about 3 % lead. Cut it dry or lightly lubricated, vacuum the chips rather than blowing them, and wash your hands after.

## Layout on the bar

![stock layout](stock-layout.png)

The picture and the Fusion archive were drawn before the stock arrived: the 3 mm jaw grip in the picture is an assumption. The published files do not show how closely the toolpaths that were run followed this layout.

- Both parts lie on their plate faces, across the bar, on its centre line.
  - Power: u 14.6–21.7, v 10.5–29.5.
  - Volume: u 29.05–35.4, v 10.35–29.65.
  - u runs along the bar and v across it, from the bar's front-left corner.
- A 1/8" outline groove runs round each part, with 1.0 between the two grooves.
- Two Ø6 locating holes go through the bar on the centre line, at u 5.5 and 44.5 (39 apart). Their midpoint is the bar centre.
- Setup 1 has the inner side up (carriers and slots). It faces 0.1 off the top. Setup 2 has the outer side up (knobs).

## Flip

Setup 2 flips the bar about its long axis. Self-centring puts the centre line back. Probe both holes: they set XY0 and show any rotation. Z0 in setup 2 is the jaw step, the surface the faced setup-1 side rests on. So both carrier faces sit at Z0, whatever the bar's real thickness.

## Check before cutting

| What | Why |
|---|---|
| The bar's thickness, at several points | The power part needs 5.81 below the faced top, and 0.094 is left under it at 6.0. With 0.1 facing in setup 1, the bar must be **at least 5.91**; down to 5.86 if the facing drops to 0.05. Below that, use the 10 mm bar |
| How deep the jaw steps grip each long edge | The layout assumes 3. The grooves need to stay clear of the grip: 4.3 is left at 3 |
| The vise's height, bed to the jaw step | Z clearance for the bar, the longest tool and the probe under the spindle |
| How far below the jaw step the vise body or screw is | The grooves along the knob edges and the Ø6 holes go through the bar |
| Tool stick-outs | Collar and nut clearance over the jaws |

The vise's repeatability (clamp, probe an edge, re-clamp, a few times) is worth a check too. The holes make it non-critical.

## In the Fusion archive

- **Root occurrences "Volume slider:1" and "Power slider:1"** are the v3 sliders in the rear's frame. The rear v13 and faceplate v12 are there too, for reference. Their timeline shows two older warnings (cuts named "slot" with lost references), from the original v1 build. They don't affect the sliders or the setups.
- **"Brass bar layout"** sits at (−25, 60, 0) mm, away from the rear. It holds:
  - linked instances of both sliders on the bar;
  - *Brass bar raw 50x40x6* (see-through);
  - *Brass bar after S1 facing (5.9 thick)* (hidden).
- **S1 Inner side up:**
  - stock: the raw bar;
  - WCS at the raw top's centre (bar frame 25, 20, 6.0), axes as the design;
  - Z0 is probed on the bare top, so the faced top, and with it every depth in the picture, is at Z −0.1.
- **S2 Outer side up (flipped about X):**
  - stock: the faced bar;
  - WCS at the faced side's centre (25, 20, 5.9), X +, Y −, Z −;
  - XY0 is the midpoint of the holes, and Z0 is the jaw step.
