# Lens v1: design and operations checklist

**This is the earlier v1 design. The lens that was actually cut is a later design, described in [`models/lens/`](../../../models/lens/README.md). The G-code for v1 is not published.**

A screen lens for **faceplate v11** (the machined one, 0.30 lens ledge), cut from **200 × 100 × 2 cast acrylic**, with a rebate round its top for a **brass frame**. **One lens, in the middle of the sheet**, two setups flipped front to back on the bed pins, one tool, **one file per setup**. **Setup 1 ran on 2026-11-20: "machined well".** Setup 2 has not run.

The Fusion project is [`fusion/lens-v1-cam.f3d`](fusion/lens-v1-cam.f3d), saved on 2026-11-20, as posted. Drawing: [`lens-v1.png`](lens-v1.png).

## Design

![section and sheet layout](lens-v1.png)

Both cast faces stay untouched over the whole viewing area, so the lens centre is the full sheet thickness: it stands flush with the faceplate face on top and goes down through the window as a plug.

| Feature | Size | Fit |
|---|---|---|
| Flange outline | 69.8 × 54.3, R0.6 | 0.1 a side in the 70 × 54.5 R0.5 recess. It locates the lens |
| Top land = bottom plug | 62.5 × 47.5, R1.0 | 0.25 a side in the 63 × 48 window, so a flip error of 0.1 can't make it bind |
| Top rebate (for the frame) | 0.55 deep, 3.65 wide at the sides, 3.40 front and back | brass 0.50 + 0.05 glue |
| Seat (flange underside) | 0.95 below the land | 0.05 glue on the 1.0-deep recess floor |
| Bottom step | T − 0.95 = 1.05 at T 2.00 | |
| Flange | 0.40 thick | bears 3.4 / 3.15 on the ledge |
| Brass frame (proposed, modelled for reference) | 69.8 × 54.3 R0.6 outside, opening 62.6 × 47.6 R1.0, 0.50 thick | 3.6 / 3.35 wide; overhangs the window edge by 0.2 and hides the ledge |

Faceplate figures are v11 as modelled ([design.md](../../../docs/design.md)), not measured on the part.

## Measure before cutting

The design depends on these values. T is the sheet thickness.

- [ ] **Room over the LCD.** The plug's bottom is **T below the faceplate face**. By the design, the LCD top is 1.85 below the face (0.30 ledge + 0.55 under it + 1.0 recess); the owner's figure is 2 mm. With the depth rod through the window, the face-to-glass depth has to be at least T, better T + 0.1. If it is short by s, the lens and frame stand s proud, unless the seat is changed.
- [ ] **Sheet thickness T**, bare acrylic, near the middle of the sheet (cast sheet varies by tenths). The bottom step is T − 0.95.
- [ ] **Film thickness** (0.05 assumed): peel a corner in the clamp strip and measure with and without.
- [ ] **The real recess and window** on the machined faceplate: 70 × 54.5, 1.0 deep, 63 × 48.
- [ ] **Brass thickness** (0.50 proposed). Only setup 2 depends on it.
- [ ] **Stick-out** of the Ø2×8 (18 assumed), and that pins and clamps stay lower than it.

## Tool and feeds

One tool for everything: **Ø2×8 S3.175 1F Upcut DLC** as T4. The lens has no inside corners, so nothing needs a smaller cutter.

| Use | Setting | Source |
|---|---|---|
| Clearing (adaptive) | 10 000 rpm, F1000, ramp 300, 0.5 down, 1.26 load; F800 at inner turns over 10°; 0.1 left on the walls | The owner's tool library, plastic row (read 2026-11-20). Setup 1 ran ok, 2026-11-20 |
| Wall finish passes | F600, full depth, 0.1 radial, ramped | chosen for this job, untested |
| Outline slot | F600, 0.25 a pass | chosen for this job, untested |
| Pin holes | F250 at the tool centre (F500 at the wall), helix | chosen for this job, untested |

No earlier part to compare with: this is the first acrylic job, and every other job was aluminium.

**No IPA on acrylic** (it crazes machined edges). Cut dry with air or the vacuum. Keep the film on both faces.

## Sheet layout (origin = sheet centre)

- The lens sits at the sheet centre, long side along X. A second lens doesn't fit beside it.
- Pin holes Ø4.05 at (±88.5, ±21.75), as the faceplate and rear.
- **Clamp strips:** 20.4 wide along both long sides, 62.7 at both short ends (the pin holes sit 11.5 from the ends). Nothing cuts beyond |X| 37.3, |Y| 29.6, except the pin holes.
- If the sheet is bowed, put it crown down so the clamps flatten it. The lens is as far from the clamps as it can be, so a clamp at the middle of each long side matters most.

## Setup 1: bottom face up (the face over the LCD)

Sheet's front-left corner in the L-bracket at Anchor 1, bed pins under it taken out, clamps on the back and right. XY0 = sheet centre, Anchor 1 + (100, 50): the exact spot doesn't matter, the holes cut here carry it to setup 2. Z0 = the bare acrylic: probe the film and set Z0 one film thickness lower; level with the G32 grid.

| Done | File | Operations | Time |
|---|---|---|---|
| [x] | L1, bottom face up | **L1 02** 4 pin holes Ø4.05, 0.3 into the spoilboard (rough 3.95, finish, spring)<br>**L1 03a/b** seat step round the plug to 1.05, then the plug wall | 13.0 |
| [ ] | Check | Before unclamping, measure the step with the depth rod from the plug face: 1.05 plus one film | |

## Setup 2: top face up

Flip front to back onto bed pins 17 and 32: holes (−88.5, 21.75) and (88.5, −21.75) on the pins. XY0 = the midpoint of the two open holes, probed at 0° and 180° as on the faceplate. Z0 and levelling as in setup 1. Clean the spoilboard first: a chip under the plug lifts the lens.

| Done | File | Operations | Time |
|---|---|---|---|
| [ ] | L2, top face up | **L2 02a/b** frame rebate to 0.55, then the land wall<br>**L2 02c** outline through the 0.40 flange, **4 tabs** 1.5 wide, flange-thick, at X ±20 on both long sides | 8.8 |
| [ ] | Check | Cut the lens free, file the tab stubs, try it in the faceplate | |

Total 22 min by path ÷ feed. In the posted files, moves above Z0.5 were raised to F1000.

There are no test notches: each file runs straight through, so a wrong Z0 shows only on the lens itself.

## Checks (2026-11-20, replay of the posted files on a 0.05 grid)

- No G0 below Z0.5. The tool never passes lower than 2.0 above either face of the lens.
- Seat step −1.05, rebate −0.55, kerf −1.10, pin holes −2.30: all on depth, nothing left, nothing too deep.
- Both faces together: flange 0.400, centre 2.000.
- Wall passes at depth, tool centre : plug and land ±32.25 / ±24.75 from the lens centre, outline ±35.9 / ±28.15: the Ø2 is outside every outline by its radius.
- An earlier build had the film in the stock; the adaptive then skimmed the film off the lens faces at the acrylic surface. That is why Z0 is the bare acrylic and the film is handled at the machine.

## Not checked

- Any cut: feeds, finish on the walls, whether the upcut lifts the sheet between the clamps.
- Flip registration: the rear's hole pairs read about 0.07 apart after a flip. Here that shows as the plug wall sitting up to that far off the land wall.
- The 0.40 flange and its 0.40 tabs: thin, and only as stiff as the web that carries them until the lens is glued in.
- The machined walls of the land and plug show as a frosted edge through the lens at an angle.

## Fusion notes (2026-11-20)

- Rebuilding the model in place (deleting bodies, sketches and setups, then recreating them) left a document in which every adaptive failed with "An unhandled exception occured 0xffffffff", and Fusion then stopped answering. The same build in a new document worked. So build a changed model in a new document, not in place.
