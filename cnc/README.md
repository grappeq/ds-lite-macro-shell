# CNC files

For each part: the CAM project and the order of operations that was run. The parts were cut on a Makera Carvera Air.

The G-code itself is not published. It was posted for one machine, one set of tools, measured stock and that machine's bed-pin positions, so it would not be safe to run anywhere else. Open the CAM project and post your own.

| Folder | Part | What's in it |
|---|---|---|
| `faceplate/` | Faceplate v11, dotted front, from a 10 mm 6082 sheet | `fusion/faceplate-v11-combo-grips.f3d` and `operations-checklist.md` |
| `rear/` | Rear shell v13, from a 15.5 mm aluminium block | `fusion/rear-v12-cam.f3d` (setup 0: the dowel holes for the flip), `fusion/rear-v13-cam.f3d` (setups 1 and 2) and `operations-checklist.md` |
| `cover/` | Battery cover v12, from a 3 mm aluminium sheet, one setup | `fusion/cover-v12-cam.f3d` and `operations-checklist.md` |
| `sliders/` | Volume and power sliders, from a 6 mm brass bar in a vise | `README.md` and `stock-layout.png` (how both parts sit on the bar), and `fusion/sliders-brass-cam.f3d` (layout and setups only) |
| `lens/` | Acrylic screen lens | `v1/`: a first design with a rebate for a brass frame, as a Fusion project. The lens that was cut is a later design; its drawings and how it was cut are in [`models/lens/`](../models/lens/README.md) |

## Things to know

- **Fusion archives** (`.f3d`) open with File > Open in Fusion. They hold the model, the setups, the tools and every operation with its speeds and feeds.
- **The sliders and the final lens were not cut from Fusion toolpaths.** Their toolpaths were made in a private CAM tool and are not published. The sliders' Fusion archive has the stock layout and both setups but no operations; for the lens, start from the drawings in `models/lens/`.
- **The checklists are a record of one run.** Read them for the order of operations, the tools and what went wrong.
- **Lessons** from the faceplate and the rear are in [docs/cnc-lessons.md](../docs/cnc-lessons.md).

## What a file posted from these archives lacks

The files that were run were not Fusion's output as posted. Scripts, which are not published, edited them afterwards, and a few programs were written by hand. If you post from the archives, you have to cover these yourself:

| What | Why it matters |
|---|---|
| **Ø1.15 drilling:** 0.2 mm pecks, a full retract and a 1 s pause after every peck | A drill snapped without this cycle. Fusion's own peck cycle is not the one that was run. |
| **M1.4 thread milling:** three radial passes of equal metal removal (0.122, 0.152, 0.175) | Fusion's passes (0.123, 0.173, 0.223) load the cutter more on each pass. |
| **C0.5 chamfers:** split into 5 passes, back and forth | Fusion posts the chamfer as one pass. |
| **Air moves:** straight moves above the part raised to F1000 | Fusion Personal posts rapids at the cutting feed, so the raw files are slow. This one costs time, not safety. |
| **Hand-written programs:** a foil skim on the faceplate's back edge, and a probing program for levelling after the flip | They are not in the archives. |
| **My maker's mark** ("KG"): engraved on the faceplate and the rear | Leave out any operation that engraves it, or put your own in its place. |

The details are in [docs/cnc-lessons.md](../docs/cnc-lessons.md) and the checklists.
