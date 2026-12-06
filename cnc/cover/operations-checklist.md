# Battery cover v12: operations checklist

A record of one run on a Makera Carvera Air. The G-code and the scripts that edited it after posting are not published; see [cnc/README.md](../README.md).

One setup, **outside face up**, from a **3.00 mm aluminium sheet** (the thickness the CAM assumes). Operations in running order. A tick means the operation ran.

**Run 2026-11-15: all six programs, complete with no issues.** XY0 at Anchor 1 + (40, 50); the G32 grid (5 × 5 over 56.5 × 63.7) read the sheet's top 0.21 from highest to lowest, rising towards +X; one tool-length calibration failed its safety margin before C1 1 and passed on the retry; no halts or overrides.

The CAM is in [fusion/cover-v12-cam.f3d](fusion/cover-v12-cam.f3d), as posted. After posting, a script **raised the moves above the stock to F1000** (each program checked) in all but C1 3, which had none. Earlier versions of C1 02, not used: the Ø6 with a 10 ring; the 1/8" with a 10 ring; a groove instead of the ring, which missed the hook-tab tops. The posted programs were replayed in a simulation (see "Checks" below). Feeds are the Aluminum rows of the tool library used for this job (read 2026-11-14); a "row" is a tool's saved speeds and feeds for a material.

**Why one setup:** the cover's inner face (z 1.67) is one flat plane with nothing cut into it, and the hook tabs end flush with it. So the sheet's underside becomes the inner face as it is, and everything is cut from the outside.

## Prep

- **Sheet:** assumed 80 × 100 (long side along the cover, setup Y). Any sheet works if it covers the cut zone below with room for clamps. **Measure its thickness** at several places first: the programs face 0.33 off the top to reach z −1.0, so the cover comes out as (sheet − 0.33). For a sheet other than 3.00, the CAM has to be changed and re-posted.
- **Flat underside:** deburr it and check that the sheet doesn't rock. It becomes the cover's inner face, which seats on the rear's recess roof.
- **XY0:** the middle of the cut zone, with X across the cover and Y along it. In model terms that's the cover's box centre (−42.73, −3.10), with the cover's back (hook tabs) toward −Y. With the sheet's front-left corner in the L-bracket at Anchor 1, it's the sheet's centre: **Anchor 1 + (40, 50)** for 80 × 100, as run on 2026-11-15 (`G10 L2 P0 X-248.858 Y-153.068`; Anchor 1 is G54 (−288.858, −203.068)). For another sheet, half its measured size each way. Take any bed pins under the sheet out.
- **Z0:** the raw top of the sheet. Probe both ends and level with the G32 grid, as on the rear.
- **Clamps:** nothing cuts beyond |X| 29.5, |Y| 36.0 (tool edges; the facing reaches furthest). Clamp the end strips at **|Y| ≥ 41**, or the sides at **|X| ≥ 32**, and keep the clamps under about **20 mm** tall: the 1/8"'s nut passes 23.1 above the top out to |Y| 43.5 (its collar, 15.6 above, stops at |Y| 38.5; T2 out 18, measured), the Ø6's collar 24.7 above out to |Y| 39.0 (assuming it sticks out 25).
- **Through-cuts** (C1 3, C1 6) go 0.3 below the sheet into the spoilboard, up to 0.67 with the Ø1.6 drill's point.
- Lubricate throughout.

## Operations

Six programs, one per tool step, so that there are fewer to run: each has one tool change, and its operations run in the order listed. T2 has two steps: the release must come after the chamfers, which need the ring and the counterbores.

| # | Tool | Operations in it (row / settings) | Time |
|---|---|---|---|
| - [x] C1 1 | T1 Ø6×18 3F DLC | **01** face: Aluminum: F900, plunge 180, 2 × 0.115 at 3.6 stepover to z −1.1, part + 5<br>**01b** face finish: Aluminum@face_finish: the last 0.1 to z −1.0 in one pass at 1.8 stepover, part + 3 (as rear S2 01b, which gave a really good finish) | 4.6 |
| - [x] C1 2 | T2 Ø3.175×12 1F Upcut DLC | **02** adaptive: **On the 1/8"** (decided 2026-11-15). Aluminum@adaptive: F300, 0.381 radial (12 %), 3 mm, ramp 50; feed optimization F240 at inner turns > 10° and arcs < r 1.6 (as rear S1 05 and S2 05a, both ok). Cuts the lower level (z −0.5), the tops of the hook tabs, and a **5.5 mm ring** round the outline to z 1.05, leaving a 0.62 skin under the ring. 2.7 cm³. The ring was 10 for the Ø6 (it won't helix into a closed channel under about 9); the 1/8" needs 3.175 + its smallest helix 1.59 = 4.8. A plain 1/8" groove instead of the ring left the hook-tab tops and the step-end strips by the side edges. Against the Ø6 version (F800, 0.72 radial, 3 mm, widest cut 3.58 mm², 12.3 min): **lighter**, widest cut 1.45 mm², about the same chip per tooth (0.025 vs 0.022 mm), 3× as long<br>**04** counterbores: Ø3.6 ×2 from the lower level to the seat z 0.8 (1.3 deep): rough Ø3.50 at F46, finish Ø3.60 at F59, spring pass (tool-centre feeds for F500 at the edge, as rear S2 06) | 40.4 |
| - [x] C1 3 | T6 Ø1.6×10 Drill S3.175 PCB | **05** screw holes: Ø1.6 ×2 through from the seats: F120, 0.3 pecks with full retract (as rear S2 07) | 0.3 |
| - [x] C1 4 | T3 Ø1×3 S3.175 1F Upcut 38L DLC | **06a** 5 Ø1.0 dots plunged 0.5 at F48 (as rear S2 10a)<br>**06b** 51 dots Ø1.1–1.9 by helix: Aluminum@helical_bore F60, 0.05 a turn, 0.5 deep (as rear S2 10b) | 16.7 |
| - [x] C1 5 | T8 90° Chamfer Ø3.175 | **07** chamfers: **CAM only: the model keeps these edges square.** They match the rear: step top edge C0.2 (rear A), counterbore mouths C0.2 (rear E), outer edge C0.15 (as the rear's recess mouth, D, so the seam shows the same V on both sides). Passes of 0.1, then 0.05, then a spring pass at the final width; the last two at **F400** (the row says F600). This tries the note from rear S2 12: make the finishing pass slower or shallower. Untested when posted. | 2.3 |
| - [x] C1 6 | T2 | **08** release: Aluminum@slot_contour: F500, plunge 200, 0.2 a pass, round the whole outline (hook tabs included) from z 0.85 to 0.3 below the sheet. **4 tabs**, 3 wide, 0.5 thick (from the sheet's bottom up to z 1.17): left side y −20 and 12, right side y −22 and 12 (model) | 5.6 |
| - [ ] Check | | Break the tabs and file the stubs. Deburr. Test the cover in the rear's recess: the hook tabs into the slots, the screws, and how well the step lines up across the seam | |

Total ≈ 70 min by path ÷ feed, plus 5 tool changes (49 with the Ø6 C1 02 and before the moves above the stock were raised, 81 with the 1/8" and a 10 ring).

## Checks (2026-11-15, replay simulation, 0.05 grid; re-run with the 1/8" C1 02 and the 5.5 ring: the same findings as the Ø6 set, totals within 0.04 mm², same bridges; the ring floor is z 1.05 all round)

- No G0 into material; no shank, collar or nut in material.
- **Below the model:** only the intended chamfer bands (each within its width: 0.2 / 0.2 / 0.15), plus single partly-filled cells on the walls and dot rims (a grid artefact).
- **Left on the model:** 0.19 mm² in all, as single cells.
- **Release:** with the 4 tabs removed, the part is free, apart from the R1.59 fillet the 1/8" leaves in each of the four sharp hook-tab root corners (0.52 mm² each, 0.62 thick, in the skin). These corners are "as on v6" in the design; file them.
- **Thin spots on the part (by design):** the hook tabs, 0.62 thick, and under the counterbore seats, 0.87.
- **The replay flags two things that are expected:**
  - C1 07's chamfers count as "gouges", because the model is square there.
  - C1 08 drops straight down 0.05 at the tab ends (23 times), at the plunge feed.
- **Not checked:**
  - Fusion's own simulation.
  - Real stick-outs: only T2's 18 is measured; T1 is assumed at 25 (it now only faces, 0.33 deep).
  - How the 3 mm sheet behaves under the adaptive with clamps only at the ends (lighter on the 1/8").
  - The sheet's flatness.
  - No independent review yet.
