# Machining checklist: first sheet

A record of one run on a Makera Carvera Air. The G-code and the scripts that edited it after posting are not published; see [cnc/README.md](../README.md).

In the order they were run. A tick means the operation ran. Times are path ÷ feed, excluding tool changes and pauses.

## Setup 0: dowel holes

- [x] S0 01 Dowel holes Ø4.05
- [x] S0 02 Dowel holes recut Ø4.10

## Setup 1: inside face up

- [x] S1 01 Face inside
- [x] S1 02 Adaptive rough inside (first run stopped by the spindle alarm, re-run at F800, 3 mm, lubricated)
- [x] S1 03 Adaptive rest 1/8"
- [x] S1 04 Outline groove

Test cuts in scrap:

- [x] S1_T1 Test pilot drill (first try snapped the drill, second passed)
- [x] S1_T3 Test drill, 10 holes (all passed)
- [x] S1_T4 Thread air pass
- [x] S1_T2 Test thread in hole R3 (passed, screw stiff the first time in)

The rest, in running order:

| Done | Operation | Time | Before starting |
|---|---|---|---|
| [x] | S1 07 Drill 9 pilots Ø1.15 | 7 min | Good bit in T4, lubricant on all 9 spots. Afterwards, check the bit and look into every hole |
| [x] | S1 09 Thread M1.4 board ×3 | 16 min | Blow out the holes, a drop of lubricant in each |
| [x] | S1 08 Thread M1.4 case ×5 | 18 min | Same. Look at the thread mill first |
| [x] | S1 05 Step under band 1/8" | 68 min | Lubricate |
| [x] | S1 06 Walls 1/8" | 71 min | |
| [x] | S1 10 Drill pivot bores Ø2.1 | 1 min | Lubricate |
| [x] | S1 11 Drill light hole Ø2.1 | 1 min | Lubricate |
| [x] | S1 12a Adaptive rest Ø2 | 75 min | Ø2×8 S3.175 1F DLC as T8. Lubricate. Feed override up to 150% once the cut looks clean |
| [x] | S1 12a2 Foil skim Ø2 | 5 min | Right after 12a, same bit. Removes the thin wall on the back edge. Override at 100%, lubricate |
| [x] | S1 12b Adaptive rest Ø1 | 115 min | Lubricate. Override 100% (F92 stays) |
| [x] | S1 13 Mark KG, engrave | 1 min | 0.1×60° DLC engraver as T9, at least 10 mm sticking out. Blow the left grip floor clean, lubricate the whole mark. Run before the flip |

S1 12 ran as the split above (12a, 12a2, 12b), in place of the old single-path Ø1 adaptive rest.

## Setup 2: front face up

Flip the sheet onto the same pins. Z0 is set from the spoilboard + 10.00.

Around the flip:

- [ ] Blow out the threads and pockets
- [ ] Clean the spoilboard and the raw frame underside, and check it for burrs: a chip lifts everything
- [x] After flipping, probe the open holes A and B at 0° and 180°, as in setup 1
- [x] Remove setup 1's paper shim. Probe the top at X ±89, Y 0 (a height probe program, S2 00: probe in and on, spindle up, run from MDI with `-v` and read the two slow-touch `PRB` lines) and shim under the left end until the right end reads about 0.08 lower than the left (±0.03). Each sheet of paper ≈ 0.09. Z0 = spoilboard beside the sheet, `G10 L20 P1 Z-` (10 + how far the paper actually raised the left end, from its no-paper reading of −83.688; paper compresses, so don't count sheets). Check: left top then reads about +0.15, right about +0.07

| Done | Operation | Time | Before starting |
|---|---|---|---|
| [x] | S2 01 Face front | 13 min | Hollow part on a thin web: start at 80% override and listen |
| [x] | S2 02 Adaptive rough front | 20 min | Lubricate. Start at 80% override, no lower (the chip gets too thin), and listen |
| [x] | S2 03 Adaptive rest 1/8" | 22 min | Lubricate. F300, as proven on S1 03 |
| [x] | S2 04 Channel mouths 1/8" | 4 min | Lubricate. F300 |
| [x] | S2 05 Walls 1/8" | 14 min | |
| [x] | S2 06 Dots helical Ø1 | 49 min | Lubricate. Override 100% |
| [x] | S2 07 Dots plunge Ø1 | 1 min | Lubricate |
| [x] | S2 08 Adaptive rest Ø1 | 15 min | Lubricate. Override 100% (F92 stays) |
| [x] | S2 09 Chamfers | 4 min | One program: C0.5 on the outer edge in 5 passes, then C0.2 on the grip walls and start/select. T7 90° bit, lubricate |
| [x] | S2 10 Outline release, tabs | 12 min | Afterwards, look along the front edge for a thin wall |

## Before assembly

- [ ] Blow out every threaded hole and run a screw through each once by hand
