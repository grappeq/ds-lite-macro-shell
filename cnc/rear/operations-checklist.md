# Rear v12 / v13: operations checklist

A record of one run on a Makera Carvera Air. The G-code and the scripts that edited it after posting are not published; see [cnc/README.md](../README.md).

Operations in running order. A tick means the operation ran. The programs were posted from two Fusion jobs: setup 0 is in [fusion/rear-v12-cam.f3d](fusion/rear-v12-cam.f3d), setups 1 and 2 are in [fusion/rear-v13-cam.f3d](fusion/rear-v13-cam.f3d). The posted programs were replayed in a simulation before they ran (see "Checks" below).

A "row" below is a tool's saved speeds and feeds for a material in the tool library used for this job (for example Aluminum@adaptive).

## Setup 0a: dowel holes A and B (outside face up, block at Anchor 1). **Done 2026-11-12**

**The plan** (2026-11-11): each dowel hole is a milled **Ø4.10 pin bore 11.5 deep** (the end a bed pin sits in; every milled hole so far fitted the pin at its top), then a **Ø3 hole through the rest**, so the probe can find the hole from the other face. Setup 0a makes A and B. C and D are milled at the start of setup 1, on the pins, from the probed A and B.

**Before:**
- **Bed pins out** of the spoilboard (the block at Anchor 1 sits over holes 17 and 32).
- **Flip the block front to back**, so the face the test holes were cut from goes **down**, and push its front-left corner into the L-bracket. The four test holes then sit at (11.5, 50 / 61) and (188.5, 50 / 61), clear of A and B.
- **G54:** XY0 at the block's front-left top corner; Z0 on the new top face. Nothing under the block.
- **The face going down was the entry face of test holes T1–T4.** Deburr it, including the marks from the stuck drills at T4, and check that the block doesn't rock. Probe Z0 away from the test holes. The Ø3's full diameter clears the bottom by only 0.1.
- **Clamps** (independent review): keep anything taller than about 2 mm **at least 15 mm from A (11.5, 28.25) and B (188.5, 71.75)**. At full depth the tool holder sits only 2–7 mm above the block top and about 6–11 mm round each hole.
  - **Front strip:** no clamp at X < 27 unless it is at Y < 15.
  - **Back strip:** no clamp at X > 173 unless it is at Y > 85.
  - **L-bracket:** near A it must stand lower than about 9 mm above the block top.
  - **Between holes:** both tools travel diagonally from A to B at Z5. Nothing taller than 5 mm may sit on that line.
- **Tools:**
  - **T2 = Ø3.175×12 1F Upcut DLC**, collar-to-tip 18–19.
  - **T13 = Ø3×12 Drill S3.175 TiN**, at least 18.5 out.
- Lubricate throughout.

- [x] **S0a 01** A and B pin bores Ø4.10, short bit (T2, ≈17 min). A, then B: rough Ø4.00 in two bands (0–6, 6–11.5) at F110, then a Ø4.10 finish helix to 11.5 at F80, then a spring pass. A faint vertical drag line on each bore wall, from the straight feed in and out, is expected and harmless. **Vacuum both bores after.**
- [x] **S0a 02** A and B drill Ø3 through (T13, ≈1 min): down each bore at F100, then 10 000 rpm, F100, 0.5 mm pecks with a full retract after each, through. The point stops 1.0 into the spoilboard. These are the exact settings of the test that passed. **Lubricate both bores before starting** (the program has no pause). Stop at once if it labours.
- [ ] Check: deburr both faces. A Ø4 pin should slide into each bore from the top; the Ø3 should be through.

**B-only variants** (2026-11-11): the same moves as B's part of the two operations above.
- S0a 01B: B-only pin bore Ø4.10, short bit (T2, ≈8.5 min).
- S0a 02 B: B-only drill Ø3 through (T13).

**If A's bore isn't milled, don't run the A+B drill operation: it would drill solid metal at A.**

An independent review (2026-11-11) found nothing serious in either program; its clamp and underside points are above.

## Setup 1: inside face up, on the bed pins through A and B. **Posted 2026-11-12**

Rear **v13** (body "rear chevron"; Fusion setup "S1 Inside up (pins in A, B)"). Replayed against the stock and the v13 mesh (see "Checks" below). Total ≈ 4.8 h (G1 at its feed, G0 at an assumed 3000 mm/min).

**Prep:**
- Bed pins in (holes 17 and 32). Deburr the bottom (outside) face; check the block doesn't rock.
- Block inside face up, A and B down onto the pins (their Ø4.10 ends face down).
- **XY0:** probe A and B through their Ø3 holes at 0° and 180°, average, and set the midpoint with `G10 L2 P1`.
  - **Measured 2026-11-12:** A (−295.984, −122.228) and B (−118.952, −165.741) in machine coordinates, averaged over 0° and 180°. B − A = (177.033, −43.513), spacing 182.302 (+0.035 on nominal). The ball sits about 0.03 off the spindle axis.
  - Origin: **`G10 L2 P1 X-207.468 Y-143.984`**, within 0.07 of the faceplate's centre on the same pins.
  - [x] Set and checked. At 0° A reads (−88.491, 21.737) and B (88.537, −21.768), within 0.013 of the expected values. Their midpoint, (0.023, −0.016), is the ball's offset at one angle. The program's XY0 is the dowel-pattern centre (model (0.056, −0.0194)).
- **Z0:** on the raw inside face. Probe both ends first and shim, as on the faceplate (the bed tilts about 0.17).
- **Block measured** (2026-11-12): **203 × 104, 15.47 ± 0.02 thick** in several places; the pins go in easily. Setup 0a set A and B from the front-left corner, so in setup 1 the block spans X −100 … 103, Y −54 … 50 (in setup 2, Y −50 … 54). The programs assumed 200 × 100; nothing cuts beyond |X| 79.78, |Y| 44.67, so they don't change.
- **Flatness:** after XY0 and a provisional Z0 on the top at X0 Y0, run the flatness probe program (S1 00) from MDI with `-v` (probe in and on). It touches 21 spots: a 5 × 3 grid at X −60 … 60, Y −36 / 0 / 36, two on each end strip (X −94 and 97, Y 10.9 / −5.5), and the centre three times. Read the slow-touch `PRB` lines; shim directly under the clamps if they disagree.
  - [x] **Run 2026-11-12.** The block is tilted +0.074 per 100 mm in X (right higher) and −0.070 per 100 mm in Y (front higher). There is also a 0.025 ridge along X ≈ 30 in every row. The centre repeats within 0.001.
  - Uncorrected, the part would be about 0.2 thicker at the left end than the right. **Correct it with the firmware grid,** saved to SD.
  - [x] **Z0 and grid, 2026-11-12:** Z0 at (−77, −42), machine Z −62.898. `G32 … I11 J3`, spread 0.189, saved with `M374`. It agrees with S1 00 within 6.9 µm RMS.
  - [x] Check run 2026-11-12: S1 00 again with the grid on. Inside the grid −62.913 … −62.879 (RMS 7 µm); the correction applied matches the grid within 1.1 µm RMS. End strips unchanged, as expected. Ready to cut.
- **Clamps** (independent review): on the end strips at **|X| ≥ 80**, and lower than 13 mm wherever |X| < 84. The facing passes' turn-arounds put the Ø6's edge at |X| 79.8; the T2 collar runs 5.5–5.9 above the top out to |X| 78.5 and the nuts 13 above out to |X| 83.5. During S1 01 keep clamps 15 mm from C (−88.5, −21.75) and D (88.5, 21.75): the collar is 6.5 and the nut 14 above the top there. Anything taller than 24 must stand at |X| ≥ 88 (the Ø6 nut while facing). **Front-edge clamps** (as fitted: clamps at the corners' sides, and on the front edge at the front-left corner and front middle, covering the front 3 mm, Y < −51): nothing cuts there (the front-most tool edge is Y −44.67), but the Ø6 nut passes over that strip at 13.86 above the top (S1 04, X −66 … 66) and 24.6 (facing), so those clamps must stand lower than 13.5 above the top. The Ø6 heights assume it sticks out 25; if it sticks out less, lower those limits by the difference.
- **Tool stick-outs:** T2 (1/8"×12) 18 measured. The Ø6 (T1) must stick out at least 14 (ring 12.64 deep; nut Ø22); 25 is what the programs were checked with. Others as before (18 in the collar; thread mill 20 assumed).
- **Reach** (checked 2026-11-12, both setups replayed): every tool's flute covers its deepest cut, no shank rubs. Tightest: S1 01 T2 11.5 of 12 (as S0a); S1 03 T6 tip 9.01 below the faced top, 0.99 of its 10 flute left above; S1 09 thread mill 3.79 of 4.4; S2 12 chamfer 1.10 of 1.54. Least stick-out that keeps the collar 1 clear: T2 13.5, T4/T6 10.5, T5/T7 10.
- Lubricate throughout; air or vacuum on the ring during S1 04.

| # | Operation | Tool | Row / settings | Time |
|---|---|---|---|---|
| - [x] S1 01 | C and D pin bores Ø4.10 | T2 Ø3.175×12 1F Upcut DLC | C then D: as S0a 01 (rough Ø4.00 in two bands at F110, finish Ø4.10 to 11.5 at F80, spring pass; tool-centre feeds). Vacuum both bores | 16.9 |
| - [x] S1 02 | Face inside, 0.4 | T1 Ø6×18 3F DLC | Aluminum: F900, plunge 180, 2 × 0.2, 3.5 stepover (tool note's 3.6), part + 5 | 8.3 |
| - [x] S1 03 | Relief (v13), Ø1.6 | T6 Ø1.6×10 PCB drill | v13 channel-end relief at model (−57.507, −34.694), from the faced top to full Ø at z 3.6 (point 0.37 into the channel floor, as designed). Aluminum row F120, 12 000 rpm; **0.3 pecks with full retract** (the row says stepdown 1; 0.3 chosen after the Ø1.15's dry snap). Runs before anything opens round it | 0.7 |
| - [x] S1 04 | Adaptive Ø6, cavity and ring | T1 Ø6×18 3F DLC | Aluminum@adaptive: F800, 3 mm, 0.72 radial, ramp 180. Cavity to the model and a 7 mm ring outside the outline, ring floor z 1.5 (below that the ring is a closed 7 mm channel the Ø6 doesn't enter). Along the ring's outer wall it side-cuts up to 10.7 axial at low radial load (≈0.74 mm², peak 2.0). Start at 80 % override. **Stopped 2026-11-12 at ≈ line 287 200** (abort, no reboot), to resume with S1 04r | 172.4 |
| - [x] S1 04r | Resume of S1 04 after line 286368 | T1 | The rest of S1 04 from the lift at line 286368: 3 s dwell, up to machine Z −3, over (51.52, 15.72), down to Z5 and at F180 to −5.49, then original lines 286370 on. Feeds only lowered, never below **F640**: 710–790 on 4.2 m where the replay finds more than the nominal 2.16 mm², then on tight arcs and curved polylines to 60·√(150 r), the machine's configured acceleration (`acceleration` 150, no `junction_deviation`, so 0.05); a script made each of these two changes. The floor is the Ø6's 80 % rule: its adaptive row alarmed at F550 on a ≈0.010 chip. Checked: same moves and same stock as the original remainder, no rapid or plunge into metal, no gouge; an independent check of the first version found nothing wrong, and a comparison finds no difference but lower feeds in this one. Re-cuts ≈ 40 s of air up to line 287 200. **Start it like S1 04:** no Z probe, Auto Leveling unticked (S1 04 started with `M495 … P1T1`, tool-length check only). `T1 M6` re-measures T1. **Run at 100 % override:** the slowing is in the program, and lower overrides take the floor under F640 | 91.2 |
| - [x] S1 05 | Adaptive rest, 1/8" | T2 | Aluminum@adaptive: F300, 3 mm, 0.381 radial, ramp 50; rest after the Ø6, to the floor z 1.5, boundary 0.1 inside the ring wall. **Feed optimization on** (2026-11-13): F240 at turns over 10° and arcs under r 1.6, re-posted. Same path as the replayed program (inserted points within 0.001), feeds only lower: 8 429 moves at F240, about half of the path the replay finds cutting more than 1 mm². Compared with the faceplate's S1 03 (same row): heavier per mm (median 0.45 vs 0.20 mm², peaks 3.0 vs 2.2), but 812 vs 3 464 mm³ and 3 mm vs 5 mm axial. Run at 100 % with lubricant; let the part cool after S1 04 first | 40.5 |
| - [x] S1 06 | Pocket rest, 1/8", narrow features | T2 | Aluminum@slot_contour: F500, plunge 200, 0.2 a pass. 3D pocket rest inside the outline to z 0.5: hook slots, volume channel, reliefs, opening corners the adaptive skips | 18.0 |
| - [x] S1 06b | Mouth relief left, 1/8", pecks | T2 | Slot-2 left mouth relief (Ø3.2 at model (−26.5, −33.48)): 0.2 pecks straight down at F200 (the row's plunge feed) from z 7.25 to 1.5. A 1/8" can't orbit in it | 0.5 |
| - [x] S1 07 | Boss pockets Ø3.9 | T2 | Ø3.9 faceplate-boss pockets ×5 to z 7.0: rough Ø3.80 at F82, finish at F93 (tool-centre feeds for the row's F500 edge feed) | 6.8 |
| - [x] S1 08 | Shield tap drills Ø1.15 | T4 Ø1.15×10 PCB drill | Aluminum@peck_drill: F120, 0.2 pecks, full retract, 1 s pause (a script added the pause to the posted program). Lubricate each spot | 1.1 |
| - [x] S1 09 | Shield threads M1.4 | T5 M1.4 thread mill | Aluminum@thread_milling: F20, 3 passes at radii 0.122 / 0.149 / 0.175, 3.75 deep, straight from Fusion (not edited after posting). Blow out and lubricate the holes | 12.2 |
| - [x] S1 10 | Pivot bores Ø2.1 | T7 Ø2.1×12 drill | Aluminum@peck_drill: 10 000 rpm, F100, 0.525 pecks, full Ø to z 1.2 (point 0.6 deeper; 1.6 of floor stays) | 0.6 |
| - [x] S1 11 | Edge skim, 1/8" | T2 | Added 2026-11-13: S1 04 left a raised lip on the outer wall's top edge, round the whole outline. The edge stays sharp to match the faceplate, so no chamfer. Aluminum@slot_contour F500, two climb contours outside the outline on the top edges (z −0.4 loop all round; back wall −3.4): **a** skim, flat bottom exactly at the edge height reaching 1.0 over it (shears what stands above the face); **b** tangent to the wall from the edge down 1.0 (trims what leans out). Replayed on the setup 1 stock: leaves the model as it is (only boundary cells of the 0.05 grid), no holder contact. The skim's height is T2's measured length against the face T1 cut in S1 02: an error shows as a step that small in a 1 mm band at the edge. Not reached: the 10 mm back notch at −7.34 (stone it) | 3.1 |

## Setup 2: outside face up, flipped front to back onto the pins through C and D. **Posted 2026-11-12**

Fusion setup "S2 Outside up (pins in C, D)". Total ≈ 4.2 h. **Moves above the stock raised to F1000** (2026-11-13, by a script; each program checked: same moves, only straight G1 moves with both ends above Z0.5 changed) in S1 06, 07, 09 and S2 01–04, 05a, 05c, 05d, 06, 09, 10b, 11, 12, 13; the rest had none. S1 05 was left as it ran. **S2 03, 04 and 05a re-posted 2026-11-14 with feed optimization on** (S2 02 was already running) and fed up again; each checked against the program it replaced: every old move's end kept, inserted points on the old path within 0.002, feeds only lower. S2 05b/d/e show as outdated in Fusion afterwards (rest ops); their posted programs were kept as they were. Don't regenerate them without a replay.

**Prep,** in this order: `M370`, flip, XY0, flatness probe program (S2 00), Z0 at (−77, −42), G32 grid, check.
- Flip the block front to back (about the long axis): C and D go down onto the pins, the outside face up. The part's faced inside sits 0.4 above the spoilboard; the block rests on its raw frame face.
- **XY0:** probe A and B (Ø4.10 bores, open on top) at 0° and 180°; set the midpoint with `G10 L2 P1`.
- **Z0:** the raw outside face, probed on the frame (or the spoilboard + 15.47). Check both ends as in setup 1.
- **Clamps** (measured from the posted programs, arcs included): on the end strips at **|X| ≥ 80** (the facing puts the Ø6's edge at |X| 79.78), lower than 12.5 mm wherever |X| < 81 (the 1/8" nut in S2 05d, 12.97 above the top), and lower than 23 mm wherever |X| < 88 (the Ø6 nut while facing, 23.17 above; it assumes the Ø6 out 25, so lower it by any shortfall). The T2 collar runs 5.47 above the top out to |X| 75.84.
- In setup 2 the part hangs on the 1.5 skin (z −1 .. 0.5 after S2 01) round its outline, and from S2 13 on the eight tabs.
- Lubricate throughout.

| # | Operation | Tool | Row / settings | Time |
|---|---|---|---|---|
| - [x] S2 01 | Face outside to z −1.1 | T1 | Aluminum: F900, plunge 180, 9 × 0.193 at 3.6 stepover to z −1.1, part + 5. From layer 4 each layer's entry drops ≈0.12 straight into metal before its arc ramp | 37.4 |
| - [x] S2 01b | Face finish to z −1, 1.8 stepover | T1 | The last 0.1 to z −1.0 in one pass at **1.8 stepover** (the row's), part + 3 so it stays inside S2 01's passes. S1 02 at 3.6 left visible ridges (seen 2026-11-12), and this face shows. Replayed 2026-11-12: at most 0.1 under the tool, part unchanged | 7.3 |
| - [x] S2 02 | Adaptive Ø6, outside to z 0.55 | T1 | Aluminum@adaptive: lower level (z −0.5), openings to z 0.55, the recess's first 1.55 | 16.8 |
| - [x] S2 03 | Adaptive Ø6, door recess | T1 | door recess to the roof z 1.67. **Feed optimization on** (2026-11-14): F640 (80 %) at inner turns over 10° and arcs under r 3, re-posted; 21 mm of path slowed | 5.3 |
| - [x] S2 04 | Adaptive Ø6, notches | T1 | U-notches and both pull notches through the walls, up to z 9.7. Cuts through the skin outside the outline at each notch (by design); up to 3.33 mm under the tool once, else ≤ 3. **Feed optimization on** (2026-11-14): F640 as S2 03, re-posted; 2.2 m of path slowed, +0.7 min | 24.6 |
| - [x] S2 05a | Adaptive rest, 1/8", outside | T2 | Aluminum@adaptive, rest to z 0.55. **Feed optimization on** (2026-11-14): F240 as S1 05 (10°, r 1.6), re-posted; 42 mm slowed | 2.1 |
| - [x] S2 05b | Pocket rest, 1/8", recess | T2 | Aluminum@slot_contour, 3D pocket rest of the recess corners to z 1.67 | 2.0 |
| - [x] S2 05c | Tab windows, 1/8" | T2 | the two hook-tab windows under the bridges: one centre-line pass each, 0.2 a pass to z 3.0, F500 (each level drops 0.13-0.2 straight down at F200) | 1.1 |
| - [x] S2 05d | Pocket rest, 1/8", notches | T2 | Aluminum@slot_contour, 3D pocket rest in the notches to z 9.7 | 41.6 |
| - [x] S2 05e | Pocket rest, 1/8", step ends | T2 | Aluminum@slot_contour: the two corners where the Chevron step meets the side edges, to z −0.5 (tool centre allowed over the edge; outside the part it only cuts skin) | 0.5 |
| - [x] S2 06 | Counterbores Ø3.6 | T2 | Ø3.6 case-screw counterbores ×5 to the z 4.4 seat: rough Ø3.50 in two bands at F46, finish Ø3.60 at F59, spring pass (tool-centre feeds for F500 at the edge) | 21.9 |
| - [x] S2 07a | Speaker holes Ø1.6 | T6 | 40 speaker holes Ø1.6 through (z −1 .. 1.5, +0.3): F120, 0.3 pecks | 10.7 |
| - [x] S2 07b | Case clearance holes Ø1.6 | T6 | 5 case-screw holes Ø1.6 from the seats into the boss pockets | 1.8 |
| - [x] S2 08 | Door tap drills Ø1.15 | T4 | door-boss tap drills Ø1.15 ×2 through (z 1.67 .. 6.0): Ø1.15 cycle with the 1 s pause (added by a script after posting) | 1.2 |
| - [x] S2 09 | Door threads M1.4 | T5 | door threads M1.4 ×2, 3.3 deep from the recess roof, radii 0.122 / 0.149 / 0.175 | 11.0 |
| - [x] S2 10a | Dots Ø1.0, plunged | T3 Ø1×3 | 11 Ø1.0 dots plunged 0.5 at F48 (as faceplate S2 07) | 1.0 |
| - [x] S2 10b | Dots Ø1.1–2.2, helix | T3 | 80 dots Ø1.1-2.2 by helix: Aluminum@helical_bore F60, 0.05 a turn (as faceplate S2 06) | 33.5 |
| - [x] S2 11 | Mark KG 2026, 30° V, 0.2 deep | **T12 0.2×30° Engraver S3.175 DLC** | KG \| 2026 at (0, −25), **0.2 deep in two passes** (0.1, then 0.2; groove 0.31 wide at the surface): Aluminum row F500, plunge 200. Changed 2026-11-14 from the 0.1×60° at 0.1 deep (0.22 wide); same strokes. Ran 2026-11-14, then run again as a spring pass: the second run left the groove cleaner (add a finishing pass next time) | 1.1 |
| - [x] S2 12 | Chamfers, 0.15 steps and spring passes | T8 90° chamfer | Aluminum F600, plunge 200. **At most 0.15 a pass, then a spring pass at the final width on every chamfer** (decided 2026-11-14, after S2 11's second run came out cleaner; the row's stepdown is 0.14). 12a–e outer edge C0.5 (both sides of the V cut, the release comes later): 0.125 / 0.25 / 0.375 / 0.5 + spring. Edge chamfers (added after S2 02 left burrs): 12f–h **A** Chevron step top edge C0.2 (tip 0.25 above the lower level): 0.1 / 0.2 + spring; 12i–m **B** Slot-1 and Slot-2 pull notches C0.5: 0.125 / 0.25 / 0.375 / 0.5 + spring; 12n–p **C** volume, headphone and power notches C0.3: 0.15 / 0.3 + spring; 12q–r **D** door recess mouth C0.15 + spring; 12s–u **E** counterbore mouths C0.2: 0.1 / 0.2 + spring. Each final pass is move for move the one in the earlier single-pass program (replayed and checked: every cut inside its 45° band, no tip below an edge's face, ~0.44 mm² where B and C meet the outer C0.5); each spring pass repeats its final pass; replayed, the finished surface is identical to the earlier program's, deepest engagement 0.30 → 0.15. Ran 2026-11-14: decent, the chamfer could be cleaner; next time try the finishing pass slower or shallower | 12.6 |
| - [x] S2 13 | Release, tabs | T2 | release groove round the outline, z −1.0 to 2.0 (0.5 past setup 1's ring floor at z 1.5), ≤0.2 a pass at F500, 8 tabs 3 wide, z 0.6 .. 1.5 (0.9 thick, clear of the chamfer): back edge x ±32, sides y 15 / −8 (left) and −8 / 24 (right), front x −57 and 56.5. Ran 2026-11-14: very clean | 27.9 |
| - [ ] Check | | | break the tabs, file the stubs (outer wall, z 0.6 .. 1.5); deburr; test the cover in the recess and the pins in the pivot bores | |

**Checks** (2026-11-12, replay simulation on a 0.05 grid; both setups in sequence, setup 2 starting from what setup 1 left):
- No G0 into material, no shank, collar or nut in material, nothing below z −0.05 outside the part in setup 1, no tip into the spoilboard.
- Gouges: none beyond the intended ones: drill points under the pivot bores (0.6) and the v13 relief (0.37), the M1.4 threads beyond their Ø1.15 holes, the V engraver at the ends of the mark strokes (≤0.06). **Since 2026-11-14 the mark is 0.2 deep with the 30° V:** whole job replayed again from S1 01 in running order; only the mark changed, 11.8 mm² below the model's 0.1 groove (up to 0.2), all inside the mark's 11.3 × 5.0; outside leftovers 6.1 → 2.0 mm² (the V now covers the model's flat groove); everything else as before.
- Left on the part: inside 9.0 mm² in all (corner slivers ≤0.55 wide, mostly ≤0.3; the shield holes' drill cones under the thread), outside 6.1 mm² (where the lower chamfer meets the step at the side edges, 0.5 mm² by 0.45 each, as docs/design.md lists; the mark's flat-groove model against the V).
- Through features: no skin left in any opening (0.01 mm²).
- Release: with the eight tabs taken out, nothing joins the part to the frame; each tab is 3 wide and 0.9 thick (z 0.6 .. 1.5). The release cuts 0.5 past the ring floor (z 1.5), so a Z0 or thickness error under 0.5 leaves no foil.
- Run times: G1 at its feed, G0 at an assumed 3000 mm/min.
- **Independent review** (a separate two-sided dexel simulation, all programs at 0.05, details at 0.01-0.02): nothing critical. Acted on: the release overlap was only 0.05 (now 0.5, and S1 05 stopped taking the ring to z 0.5: −126 min), the clamp zone (now |X| ≥ 80), the step-end corners (S2 05e), the 1/8" rubbing the ring wall (boundary 0.1 in). Left as reported: 45° walls 0.2-0.45 proud at (±31.85, 35.0) 6.3 tall, (±44.43, 34.95), (−32.81, −28.39), (−56.0, −27.95), and the top of the bay back wall over the L switch 0.5 high over 0.4 × 1.7 at (−60.88, 22.72): file them or check the fit. The facing layers enter on a ≈48° arc into 0.2 of metal at F900 (as the faceplate's facing, which ran clean); the chamfer passes start with a straight 0.5 V plunge at F200; the dots' F60 is the tool-centre feed (faceplate practice; pitch 0.038-0.077 a turn by diameter); one 0.5 mm stretch of S2 05d slots 0.4 deep outside the part.
- **Not checked:** the real stick-outs (only T2's is measured), clamp heights, chip evacuation, the Carvera's rapid speed, how the part behaves on the 1.5 skin during setup 2.

**Dowel-hole tests and dropped plans (setup 0), newest first.** T1–T5 are test holes in the block:
- [x] T3d, Ø3 drill test in T3's floor (Ø3×12 Drill S3.175 TiN): passed.
- S0 01a, S0 01b: the old milled A–D plan, never run.
- [x] T4c, Ø4 HSS drill, gentle (0.5 pecks, 0.02/rev): the 4 mm drill stuck again. The drill idea is dropped.
- [x] T4a, Ø2.0 pilot, then T4b, Ø4 HSS drill (8000 rpm, F400, 2 mm pecks): T4. The pilot was fine; the 4 mm drill stalled the spindle on its second peck (halt line 19) and got stuck.
- [x] T3a, pre-hole with the short bit, then T3c, Ø4 HSS drill (5000 rpm): T3. The drill grabbed about 2–4 mm down (halt line 19) and stalled the spindle: "Spindle alarm, power off/on required". The drill came out undamaged.
- [x] T2a, rough with the short bit, then T2b, finish with the long bit: T2, the two-tool method with a Ø4.10 finish. The pin still doesn't go all the way through.
- [x] T1a, Ø4.10 in bands, then T1b, spring pass: T1, the one-tool method at F500. Rubbing and chatter. The probe read about Ø4.19 × 4.26 at 2.5 deep, the pin went in at the top but not through the bottom, and the spring pass made "unsettling noises". T1 is spent.
- S0 01, dowels A–D Ø4.10: never run.
- T3b, pre-hole with the long bit: never run. The long bit was dropped from T3.
- T5a, Ø2.0 pilot, and T5b, Ø4 HSS drill: never run. T4 was re-drilled instead.
