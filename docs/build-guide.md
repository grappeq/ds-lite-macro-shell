# Build guide

What you need to make the shell and fit a DS Lite into it. The reasons and the exact dimensions are in [design.md](design.md); this page collects what a builder needs first.

## What you need

**A donor DS Lite** with a working bottom screen. The faceplate assumes the touch membrane is disconnected and removed (as the gb9k original does).

**Screws and pins** ([design.md, Fasteners](design.md#fasteners)). Screw heads must be at most Ø3.4 and 1.2 high; check your supplier's datasheet.

| Item | Qty | Where |
|---|---|---|
| M1.4×6 pan head | 5 | Case screws, rear into faceplate |
| M1.4×4 pan head | 4 | Battery cover (2), Slot-2 shield (2) |
| M1.4×3 pan head | 3 | Board to faceplate |
| Ø2 × 10 pin | 2 | L/R button pivots |

**Stock, as machined here:**

| Part | Stock |
|---|---|
| Faceplate | 6082 aluminium sheet, 200 × 100 × 10 |
| Rear shell | Aluminium block, 200 × 100 × 15.5 |
| Battery cover | Aluminium sheet, 3 mm |
| Sliders | CW614N brass flat bar, 50 × 40 × 6 |
| Lens | Cast acrylic sheet, 2 mm |

**Cutters.** The parts are designed round a 1/8" (3.175) end mill, so inside corners are R1.6 or larger, with a Ø1 end mill for the faceplate's small corners and the dot pattern. Threads are M1.4×0.3 on Ø1.15 holes: tapped in the first plan, thread-milled in the Fusion jobs. The full lists are in [design.md, Tools](design.md#tools) and in each part's `cnc/<part>/operations-checklist.md`.

## Printing the parts first

Print and fit every part before cutting metal. Each revision here was tested that way, and several fit problems were only found by a print.

Print a plain-front faceplate (`-v11-plain` or `-v12-plain`): the dotted pattern is designed for a cutter. v11 is the version that was machined; v12 was printed, and only has a thicker ledge under the lens.

**Change the screw holes before you print.** The threaded holes are modelled for metal: Ø1.15, the size to cut an M1.4×0.3 thread in. That is too small for a self-tapping screw in printed plastic. In CAD, resize these holes to suit the screws you will use, and print a small test piece first:

| Part | Holes | For |
|---|---|---|
| Faceplate | 5 | Case screws |
| Faceplate | 3 | Board screws |
| Rear shell | 2 | Battery cover screws |
| Rear shell | 2 | Slot-2 shield screws |

The faceplate has one more Ø1.15 hole that no screw uses. The Ø1.6 holes are clearance holes, where the screw passes through freely, and can stay as they are. The STL files have the Ø1.15 holes as modelled, so start from the STEP files.

A printed shell does not need the insulation described below.

## Machining

Start at [cnc/README.md](../cnc/README.md). In short:

- The faceplate and the rear are each cut from both sides. A short first setup ("setup 0") makes dowel holes that fit the Carvera Air's 4 mm bed pins; setups 1 and 2 then cut one side each, flipped on those holes. The battery cover is one setup.
- No G-code is published. Post your own from the CAM projects in `cnc/`.
- [cnc-lessons.md](cnc-lessons.md) lists what went wrong the first time, with a checklist for the next part.

## Before you close the case

**The aluminium shell is at battery minus.** The cartridge slot shields and the L/R switch cans connect the board's ground to the shell. On this build the battery fuse (F2) blew after a screen swap; the suspected cause is the new screen's bare metal back pressing on the battery test pads under it. That cause was not observed directly.

- Insulate the whole back of the screen (Kapton tape, or the film from the original screen).
- Put Kapton over the cluster of test pads on the board's button side.
- With the battery out, measure from the battery fuse's load side to the shell while pressing on the screen. It must not drop to a short.

## Assembly

- **Sliders go in from inside, before the board.** Lift each one over the rib or ledge, push the knob out through the wall opening, and let it drop. The switch nubs drop into the sliders' open-top slots when the board goes down.
- The board screws to the faceplate (3 × M1.4×3); the rear then screws to the faceplate (5 × M1.4×6).
- The lens goes on the faceplate's ledge with double-sided tape; its brass frame is glued to the lens with CA glue ([lens notes](../models/lens/README.md)).
- The battery cover hooks in on its two tabs and takes 2 × M1.4×4.

## Open items

The design still has unverified points; they are listed in [design.md, Open items](design.md#open-items-to-check-on-the-next-print).
