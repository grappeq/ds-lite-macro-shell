# DS Lite Macro rear — current design

> **Public copy.** These are the working notes behind the design. They were written by an AI assistant (Claude) working with the owner of this project, so "the user" means the owner. References to the private design log have been removed.
>
> **Source tags** say where a number or statement comes from:
> - **[scan]**: measured on a 3D scan of the stock DS Lite bottom shell.
> - **[STEP]**: taken from the faceplate STEP.
> - **[model]**: a design choice, or a value read from the CAD model.
> - **[measured]**: measured on the CAD models (sizes, volumes, sections, clearances), not on a made part.
> - **[user]**, **[user choice]**: decided, reported or measured by the owner, for example on a print or at the machine.
> - **[assumed]**: not measured.
> - **[estimate]**: an estimate, not a measurement.
> - **[photo]**: read from a photo of the board.
> - **[board file]**: from a third-party DS Lite board layout (C/USG-CPU-10), which is not published.
> - **[base9]**: position or layout taken from a third-party reference model, which is not published.
> - **[manual]**: used once, for how the power switch moves; the notes don't say which manual.
>
> File names mentioned here that are not in this repository are unpublished working files: the stock-shell scans, the ScanRuler project, the board files, earlier revisions, scripts and G-code. The [README](../README.md#what-is-not-here) says why. Where a status line differs from the README's table, the README is newer.

This page is the reference for the parts **as they stand now**.

| Part | Revision | Files | Status |
|---|---|---|---|
| Rear shell | **v13** | `models/ds-lite-macro-rear-v13-nomark.step` / `.stl`: v13 without the maker's mark | **v13 = v12 with the volume slider channel's left end opened 2.0** after the v12 print: the 1/8" end 0.46 further out and a Ø1.6 drilled corner relief, 0.4 into the outer wall ([Rear v13](#rear-v13-volume-channel-end)). Not printed. **v12** (printed: "works well" [user]) is **v10 on a floor 1.0 thicker, with the Chevron back** ([Rear v12](#rear-v12-raised-floor-and-chevron-back)). The outside face is at z −1.0, with one 18° step down to a z −0.5 lower level that carries 147 dots and the KG | 2026 mark, and a C0.5 outer edge. Everything above z 0 is v10 unchanged [measured]. Built in Fusion on a raised-floor base model, and checked there. v10 (printed [user]; no notes on the print yet) is superseded and not published |
| Sliders (volume, power) | **v3** | `models/sliders/volume-slider.step`, `power-slider.step` | Machinable plate + knob + carrier with an open-top slot for the switch nub, for rear v13 and faceplate v12 ([Sliders](#sliders)). No published scan or model of the DS Lite's sliders exists, so they are designed from the board photo, the rear and the stock scan. Nub height and both travels are estimates. **v2** has lower knobs (4.2 / 4.34 tall), so the sliders can be put in from inside: lifted over the rib or ledge, then pushed out through the opening. The v1 prints couldn't be put in. **v3**: longer plates, power slot 1.50 for the measured 1.31 nub and run 0.20 past its measured tip, power part 7.1 tall with a 9.0 knob. The v3 power print with that slot fits [user]; its last two changes (top 9.65, knob 9.0) are not printed |
| Battery cover | **v12** | `models/ds-lite-macro-battery-cover-v12.step` / `.stl` | v6 made 2.67 thick (z −1.0…1.67), flush with the rear's face and seated on its lowered z 1.67 roof, with the rear's step and dots carried across it. Counterbore seats at z 0.8, so the pan heads stay below the lowered face. Plain outline (S1 under it); two hook tabs. Printed, and works ([Open items](#open-items-to-check-on-the-next-print)) |
| Faceplate | **v12** (adapted from gb9k GameboyMacro, 4-button, MIT) | **Main, combo-grips front:** `models/ds-lite-macro-faceplate-v12.step` / `.stl`. **Plain front:** `models/ds-lite-macro-faceplate-v12-plain.step` / `.stl`. **Machined:** v11, same names with `v11`. Original in `models/reference/faceplate-gb9k/4-buttons/Faceplate.step` | **v12 = v11 with the screen-pocket ceiling 0.35 lower**, so the lens ledge is 0.65 instead of 0.30; nothing else changed [user]. Not printed. v12 is printed next, with rear and cover v12, to test the fit [user]; the Fusion job stays on v11 [user]. **v11 stays in `models/`** while the first aluminium part is cut from it. **v11 = the final v10 plus the M2 webs** on the hidden inside face, which cut Ø1 work [user]: both front-corner bosses webbed to the skirts, the pocket in front of S4, and behind both pivot posts. Nothing else changed. A printed v11 prototype is confirmed working [user]. v10 was **final** after its print [user]. The main file carries the [combo-grips front](#faceplate-front-combo-grips); the plain file is the same part with a plain front, and is what was printed. Next: machined from 10 mm 6082 sheet. The Fusion CAM job is built and checked, and the first sheet was started on 2026-11-08 ([machining plan](#machining-plan)). Widened to the rear outline; face raised by the lens thickness, with a 70 × 54.5 recess for the cut-down DS Lite lid lens round a 63 × 48 window, and recesses round the D-pad, ABXY and start/select. Goes with rear v12 and cover v12. Machinable with the [tool set](#tools) plus a Ø1×3 end mill: spots that bit can't reach are modelled solid, and the D-pad's four inner edges have R0.3 fillets. v9 fixed the lens recess from the printed v8. v10 is v9 after its print. The plain v10 imports into Makera CAM [user]. The combo-grips file hasn't been through Makera CAM, because the job is programmed in Fusion |

v6 (with the lip), rear v7, faceplate v7 (lip removed, before the raised face), faceplate v8 (printed), faceplate v9 (printed), faceplate v10 (printed, plain and combo-grips files), rear v10 (printed) and cover v6 are superseded and not published.

Source model: a ScanRuler project (not published) with rear v10, faceplate v11 and cover v6. Faceplate v12 was made outside it, in FreeCAD from the v11 STEPs. Rear and cover v12 were made in Fusion, from the raised-floor base model; a script (not published) rebuilds their Fusion timeline. The ScanRuler project holds the aligned scan, the measurements, and the rear and cover features. Faceplate v11 is two bodies imported from the v10 STEPs (combo-grips and plain), each with the "FP web" features after it; the plain copy also has its light hole recut. The tree's own faceplate body (v10, plain) is kept hidden: it fails the kernel's check, so no feature can join to it. The combo-grips front itself was cut by a script (not published) on a copy of the plain v10.

**On this page:**
- [Conventions](#conventions)
- [Design principles](#design-principles)
- [Key decisions](#key-decisions)
- [Stack-up and interfaces](#stack-up-and-interfaces)
- [Rear v7 and faceplate v9](#rear-v7-and-faceplate-v9)
- [Faceplate front: combo-grips](#faceplate-front-combo-grips)
- [Rear v12: raised floor and Chevron back](#rear-v12-raised-floor-and-chevron-back)
- [Rear v13: volume channel end](#rear-v13-volume-channel-end)
- [Sliders](#sliders)
- [Features by area](#rear-shell-v6--features-by-area)
- [Fasteners](#fasteners)
- [Tools](#tools)
- [Machining plan](#machining-plan)
- [Rule exceptions](#rule-exceptions)
- [Open items](#open-items-to-check-on-the-next-print)
- [Review history](#review-history)

## Conventions

**Source tags:** every number carries one of these.
- **[scan]** — measured on the stock DS Lite bottom-shell scan.
- **[STEP]** — taken from the faceplate STEP.
- **[board file]** — from the C/USG-CPU-10 layout, fitted to the rear frame (±0.3).
- **[base9]** — position or layout taken from the third-party `ds_lite_base9.stl`. Its licence is unknown, so its geometry is never traced.
- **[assumed]** — not measured.
- **[model]** — a design choice.

**Frame:**
- Z = 0 is the exterior floor of rear v10, and +Z points into the part. **From rear v12 the outside face is at z −1.0** (and −0.5 below the Chevron step): the floor was thickened outward and the frame kept, so every coordinate in these docs and the ScanRuler project stays valid.
- −Y is the front edge, where the GBA Slot-2 is; +Y is the hinge side.
- X is centred between the side walls.
- When you look at the inside from +Z, +X is on your right. The board's top side faces the rear, so board photos and the `.brd` file show it mirrored in X.

**Machining rules:** 1/8" (3.175) tooling; vertical internal radii ≥ 1.6; walls ≥ 1.2; floor ≥ 1.2. At most two setups. Exceptions are listed under [Rule exceptions](#rule-exceptions).

**Version numbers (from rear v5):** the rear sets the revision number. A new revision of the battery cover, or of any other part that mates with the rear, takes the rear's number, so parts with the same number go together. A part that hasn't changed keeps its old file until it next changes. Older files keep their old numbers (cover v1–v3 and v5). **Exception [user choice]:** the faceplate has changed alone since rear v7 and is numbered on from it (v8, then v9 after the v8 print). Both then moved to v10 together [user choice], so rear v10 and faceplate v10 go together, with cover v6. Only a printed part gets a new revision. **Rear and cover go from v10 to v12** [user], skipping v11 so that they pair with faceplate v12 for the next print.

## Design principles

These rules have guided every revision. A change that breaks one is listed under [Rule exceptions](#rule-exceptions) or recorded as a user decision.

**Sources and honesty**
- Every number is tagged with where it came from. A guess is never presented as a measurement.
- The stock DS Lite shell is the reference for clearance. Where the stock shell has material, nothing on the board or cartridge reaches it, so adding material inside the stock outline is safe. Going past it needs a reason and a check.
- Third-party files:
  - `ds_lite_base9.stl` (licence unknown): positions and layout ideas only, never traced.
  - The gb9k faceplate (MIT): used, and may be modified.

**Fit**
- The faceplate is fixed: it sets the screw axes, the seam, the pivot posts and the board position.
- Test-fit notes from prints override the model. Heights or gaps the user measures on a print are tagged as user decisions.
- Moving parts (sliders, cover tabs, cartridge) get explicit running clearance:
  - 1.4 for the 1.0–1.2 slider plates;
  - a 1.5 tab passage;
  - stock-shaped lane features.

**Machining**
- 3-axis Carvera Air, at most two setups (inside +Z, outside −Z), no undercuts.
- Rear and cover: one 1/8" (3.175) flat end mill for all milling, so every vertical inside corner is R ≥ 1.6. The rear's model is filled to what a Ø1×3 leaves [user choice], so where only the 1/8" is used the corners stay larger than modelled. Where a sharp corner is needed for fit, add a relief (dog-bone or T-bone) rather than a smaller cutter.
- Faceplate: the 1/8" for bulk removal, plus a Ø1 mm flat end mill with a 3 mm flute for rest-machining. Every inside corner is R ≥ 0.5, and nothing narrower than 1.05 is left to cut [user choice]. Spots that bit can't reach are modelled solid, so the model shows what the machine leaves [user choice]. No longer-reach Ø1 is used [user choice].
- Walls and floors ≥ 1.2, unless an exception is justified.
- Hole sizes are limited to the [tool set](#tools): Ø1.6 clearance, Ø1.15 tap drill, Ø2.15 pin bore.
- One screw family: M1.4×0.3 pan head everywhere, in three lengths.
- Every change is checked before export:
  - the solid's own check (closed, valid, no slivers or contacts);
  - a STEP round trip;
  - fit against the cover and faceplate;
  - rays against the stock scan;
  - a cutter-reachability check of the changed area.

**Files**
- One ScanRuler project (not published) holds the scan, the rear, the cover and the faceplate.
- Exports are always overwritten in `models/`. Older revisions are set aside and are not published.
- An unsuffixed name is a part's main file. A suffixed file beside it, such as `ds-lite-macro-faceplate-v11-plain`, is an alternate of the same revision, not an older one.
- Version numbers follow the rule above.

## Key decisions

The current design rests on these.

| Area | Decision |
|---|---|
| Base design | DS Lite internals, gb9k 4-button faceplate (MIT), rear reverse-engineered from a scan of the stock bottom shell, 6061 aluminium |
| Floor and bosses | Floor z 1.5; case-screw bosses Ø6 with pockets for the faceplate bosses; P3 and PostR removed (stock lid-hinge parts) |
| Speaker | Stock DS Lite speaker; concentric grille of 40 × Ø1.6 holes (on the clearance drill) |
| Hinge-wall windows | Closed (they weren't LED windows) |
| Battery cover | Flat plate flush with the outside face (2.37 to v6, 2.67 from v12). Two hook tabs at the back, two M1.4×4 screws at the front |
| Cartridge lane | Copy stock: stepped recess and bay, lane wall at z 6.3 with a stock-shaped foot, notch for the connector end, floor behind the slot cut back to y −33.45 |
| Bay back wall | One continuous wall bridging the hook slots; 1.5 tab windows under the bridges; one back step |
| L switch | Wall over BUT_L at z 5.4, from the test fit |
| Sliders | 1.4 gap behind the wall, cut through from outside; full-length volume rib, with the cover bosses moved out to make room |
| Case screws | M1.4×6 pan head; counterbore to z 4.4 so the screws are short |
| S1 | Under the battery cover; the cover has a plain outline |
| Threads | M1.4×0.3 everywhere; Ø1.15 tap drill (≈64 % thread, easy on the tap, same as the faceplate) |
| Versions | Mating parts take the rear's version number |
| Tools | Five tools for the rear and cover; a sixth (Ø1 mm end mill) for the faceplate |
| No lip (v7) | Rear cut flat at the seat; faceplate widened to the rear outline, so the seam is a flat joint on the outside wall |
| Faceplate face (v8, v9) | Window 63 × 48 inside a 70 × 54.5 R0.5 lens recess, enlarged after the v8 print [user choice]; face raised by the lens thickness so the cut-down DS Lite lid lens sits flush in a recess; the D-pad, ABXY and start/select sit in recesses of the same depth, so the plate at the buttons keeps its thickness. Shapes inspired by Boxy Pixel's CNC Macro front (ideas only) |
| Faceplate | Adapted gb9k faceplate (v6): R0.5 inside corners including the D-pad opening, lens recess and L/R slots; narrow slots and the hidden gap filled; the 45° teeth made square |
| Faceplate final (v10) | Fit confirmed final after the v10 print. Front look **combo-grips** is the main design; a plain-front file is kept beside it. Machined from 10 mm 6082 sheet [user] |
| Faceplate v11 | v10 plus the M2 webs on the inside, to cut Ø1 time. M1 and M4a/b/c are not done [user]. Rear stays v10: the faceplate moves on alone again |
| Faceplate v12 | Screen-pocket ceiling 0.35 lower, for a 0.65 lens ledge instead of gb9k's 0.30 skin. Set from the measured LCD height (2.6, designed for 2.7) [user] |
| Rear and cover v12 | Outside face out 1.0 to z −1.0, cover 2.67 [user]. Chevron back picked from rendered concepts [user]; its step is the faceplate's own D-pad-side well wall, mirrored |

## Stack-up and interfaces

| Item | Value | Source |
|---|---|---|
| Rear outside | 134.10 × 74.45, height 13.24, z −1.0…12.2365 (v12; 12.24 from v7 to v10) | [measured] |
| Rear volume / mass | 26 111.5 mm³, ≈ 70.5 g in 6061 (v12; v10 20 656 mm³) | [measured] |
| Faceplate volume / mass | Combo-grips 14 277 mm³, ≈ 38.5 g in 6082. Plain front 15 045 mm³, ≈ 40.6 g. Both with `lens_t` 1.0 | [model] |
| Faceplate size | 134.10 × 74.45 × 9.20 (z 5.3365291…14.5365291), both fronts | [model] |
| Cover volume / mass | 4 817.2 mm³, ≈ 13.0 g in 6061 (v12; v6 4 666 mm³) | [measured] |
| Faceplate placement | rotate 180° about Y, then translate (+0.174, −3.354, +13.26) | X, Y: [STEP] screw axes vs [scan] pockets; Z: [scan] hinge strip |
| Faceplate face | z 14.5365291 = 13.5365291 + `lens_t` | `lens_t` 1.0 [assumed] until the lid lens is measured |
| Recess floors (lens ledge, D-pad, ABXY, start/select) | z 13.5365291, the gb9k face height, so the plate at the buttons is as thick as gb9k's | [STEP] |
| Screen-pocket ceiling (v12) | z 12.8865291, 2.80 above the board face, so the lens ledge is 0.65. The LCD measures 2.6 above the board face as fitted [user, caliper]; designed for 2.7. v8–v11: z 13.2365291 (3.15), a 0.30 ledge | [STEP], [user] |
| Faceplate seat on the rear wall top | z 12.2365291, flat joint, outsides flush | [STEP] / [model] |
| Hinge-wall top (faceplate rests on it) | z 9.2365291 | [STEP] (stock 9.24 [scan]) |
| Back face (hinge side) | y 37.2052566, flush with the faceplate's back face | [STEP] |
| Faceplate PCB-boss ends (board front face) | z 10.09 | [STEP] |
| Board rear (component) face | z ≈ 9.09 | [STEP] − 1.0 board [assumed] |
| Interior floor | z 1.5 | [model] (stock 1.33–1.60 [scan]) |
| Outside face (v12) | z −1.0 above the Chevron step, z −0.5 below it; dots to z 0 | [model] |
| Battery-cover seat | z 1.67 (v12; 2.37 to v10 [scan]) | [model] |

**Case-screw axes** (faceplate bosses, [STEP] placed): S1 (−59.294, −29.545) · S2 (59.406, −29.545) · S3 (52.056, 22.505) · S4 (35.206, 31.705) · S5 (−35.244, 31.655).

**Board → faceplate screws** (no rear hole needed): (−57.85, 17.61) · (−47.90, −12.54) · (40.21, −7.09) [STEP].

**Board:** C/USG-CPU-10. The layout and photos are third-party files and are not published. Every part footprint was put in this frame by a mirror in X, then a fit of the board's 8 mounting holes to the 8 axes above (RMS 0.18). The layout file has **no heights**. The only height limit used is the stock shell: where the stock shell stands at height h under a part, that part hangs no lower than 9.09 − h.

Key parts, as footprint extents in this frame [board file]:

| Part | Board ref | x | y | Rear feature that serves it |
|---|---|---|---|---|
| GBA (Slot-2) connector | P1 | −28.9 … 33.9 | −20.8 … −7.3 | Slot-2 notch and path |
| DS card (Slot-1) | P2 | −19.6 … 23.0 | −3.6 … 31.8 | Slot-1 notch |
| Battery connector | P7 | −23.9 … −18.2 | 2.5 … 16.2 | Bay right side open to the floor between the lug notches |
| Volume slider | VR3 | −53.1 … −37.7 | −31.9 … −28.7 | Volume notch and rib; bay front wall at 6.8 |
| Power switch | SW13 | 56.5 … 61.4 | 7.4 … 21.3 | Power notch and ledge |
| Headphone jack | P8 | 38.3 … 55.7 | −33.6 … −19.7 | Headphone notch |
| L / R button switches | BUT_L / BUT_R | −60.4 … −55.4 / 55.5 … 60.4 | 23.5 … 26.7 | Trigger clearances; L switch notch |
| Charge port | P9 | −31.3 … −22.2 | 28.3 … 33.9 | DC notch |
| LEDs | DL1–3 | 56.8 … 60.6 | 30.1 … 32.5 | Button side, under the faceplate: no rear feature |

## Rear v7 and faceplate v9
Rear v7 and faceplate v7 started as a test of note 36 ("Remove this lip and make the faceplate wider to match") and became the chosen design [user choice]. Faceplate v8 then added the flush shoulder corners, a new window and the raised face with its recesses. The rear sections further down were written for v6; the differences are below:

| Part | Change | Values |
|---|---|---|
| Rear v7 | Everything above the seat is cut away, so the 1.2 lip is gone. The rear's top is now one flat face, from the outside wall to the cavity | Top z 12.2365291 (= `seat_z`) [STEP]. 134.10 × 74.45 × 12.24; 20 816.8 mm³ at v7, 20 655.8 mm³ at v10 [model] |
| Faceplate (from v7): band | A 1.3-wide band added round the sides and front, from the old skirt edge out to the rear outline: same R5.05 front corners, ends at y 27.6 with the rear's R0.5 corners. Full plate thickness | z 12.2365291 to 13.5365291, as the old skirt [STEP] |
| Faceplate v9: side notches filled | The 0.4 notches between the band's end and the corner blocks are filled (note 39), so both side walls run straight from the front corner to the back corner. Above the seat only: the rear's end and the 0.4 gap below the plate are unchanged | "FP side notch fill", z `seat_z` to `lip_top + lens_t`, y 27.1…28.1 [model] |
| Faceplate (from v8): shoulder corners | Both corner-block walls moved out 0.55 onto the band's plane (note 37); their R3.5 back corners re-centred | x 67.106 / −66.994, z 9.2365291–13.5365291; arc centres (63.606 / −63.494, 33.7052566) [model] |
| Faceplate (from v8): window | **63 × 48**, R0.5 corners [user choice], same centre as gb9k's 57.5 × 39.15. Through the lens ledge over the screen pocket: 0.30 thick in v8–v11, 0.65 from v12 | x −31.4441…31.5559, y −26.1197…21.8803 [model]. For scale: the stock DS Lite bottom window is 68.6 × 53.0 [scan], and its centre lands within 0.23 of gb9k's [scan, registered on the ABXY and start/select holes, RMS 0.11] |
| Faceplate (from v8): raised face | Whole top raised by `lens_t` | Face z 14.5365291 [`lens_t` 1.0 assumed] |
| Faceplate v9: recesses | All `lens_t` deep, floors at the old face (13.5365291), vertical walls:<ul><li>**lens:** **70 × 54.5**, R0.5, enlarged after the printed 69 × 54 R2 was too small [user choice]; x −34.9441…35.0559, y −29.3697…25.1303. The border round the window is 3.5 at the sides and 3.25 top and bottom;</li><li>**D-pad:** circle R13 on the D-pad centre;</li><li>**ABXY:** circle R13 on the diamond centre;</li><li>**start/select:** R3 stadium round both holes.</li></ul>The Ø2 light hole at (60.21, 33.21) is cut through the raised face | Centres [STEP]: D-pad (−51.3691, 3.7803), ABXY (51.2649, 6.3963), start/select (41.8009, −25.9197 / −18.4197). Lands to the lens recess: D-pad 3.42, ABXY 3.21, start/select 3.75; D-pad to the side 2.62, ABXY 2.84; lens recess to the front edge 7.87 [model] |

- **Fit:** the outside faces of faceplate and rear are flush on both sides and the front. They meet in a flat joint at z 12.2365291 [model].
- **Location:** with no lip, the 5 case screws locate the faceplate (M1.4 in Ø1.6). Its inner walls also sit 0.1–0.3 inside the rear's cavity walls (0.65–1.1 in places) [model].
- **Unchanged:**
  - the hinge side and the back face (no lip there before either);
  - the shoulder-button corners, including the 0.4 gap below the seat between the rear's end (y 27.6) and the faceplate's corner blocks (y 28.0);
  - cover v6;
  - all tooling.
- **Machining:** the band, the raised face and all four recesses are open and 1.0 deep. The 1/8" cuts them from the front; the Ø1 mm finishes the lens recess's four R0.5 corners, well inside its 3 mm flute. The rear needs 1.3 less stock height; the faceplate needs `lens_t` more.
- **Faceplate v10, plain front:** 15 045.2 mm³, ≈ 40.6 g; 720 faces; touches the rear at the seat; 4.86 clear of the cover [model].
- **Faceplate v11:** combo-grips 14 393.2 mm³ (963 faces), plain 15 161.8 mm³ (679 faces); +116.6 mm³ each, from the M2 webs.
- **Faceplate v12:** combo-grips 14 846.7 mm³ (951 faces), plain 15 615.3 mm³ (667 faces); +453.5 mm³ each (≈1.2 g in 6082), from the lowered screen-pocket ceiling.
  - The webs sit at z 10.2865291 inside the board outline (0.2 above the board face) and at z 9.2365291 behind the posts, outside the board.
  - They clear the rear by ≥1.39, apart from the pivot webs, which sit flat on its hinge band. Every hole is unchanged [model; review].

## Faceplate front: combo-grips
The main faceplate file carries the combo-grips front [user choice], picked from the third round of front-look concepts (not published). It is the plain v10 with these cuts on the front, all above z 13.0:
- **Swept wells:** the D-pad and ABXY recesses run out through the side edges in channels tilted 18° toward the front, floors at the recess level (z 13.5365291).
- **Dots:** 132 flat-bottomed dots in the raised face, Ø1.0–2.2 and 0.5 deep (to z 14.0365291), pooled in the two front corners and fading toward the middle. At least 0.61 of land to a wall, 0.96 between dots [model].
- **C0.5 chamfer** on the top outside edge, carried across each well's mouth at the well floor, so its lowest point is z 13.0365291.
- **Light hole** Ø2.004 instead of Ø2.0, so the STEP reads back without loose edges.

In v10, nothing at or below z 13.0 differed from the plain front apart from that hole, so every fit is as printed [sections compared in FreeCAD]. 1 003 faces, 14 276.5 mm³, no B-spline faces. The top 2 mm was test-cut in aluminium from the front's SVG, and the user is happy with it [user]. v11 adds the same M2 webs inside to both files; v12 lowers the screen-pocket ceiling in both.

**Plain front:** `models/ds-lite-macro-faceplate-v12-plain.step` / `.stl`. Use it for a non-stylised faceplate. The round-3 variants were cut on a copy of the plain v10 (superseded, not published); a new look should start from the plain v12.

## Rear v12: raised floor and Chevron back
Rear and cover v12 are rear v10 and cover v6 with two changes. They skip v11 so that they pair with faceplate v12 for the next print [user]. The two changes, both chosen by the user:
1. **The floor change:** the outside face moves out 1.0 and the cover thickens to match. Built first as a raised-floor base model.
2. **The Chevron back:** the styling cut into that new 1.0 layer, built in Fusion and checked (the checks are listed below).

Nothing above z 0 changed: the rear's sections at 20 planes from z 0 to 12.2 are identical to v10's (XOR 0.000 mm² [measured]), so every inside feature, the faceplate seat and every fit inside are as v10. The cover above z 0.8 is identical to the raised base. The sections further down still give v10's and v6's heights; the cover interface below replaces them.

**The back** [model]:
- **Step:** the faceplate's D-pad-side lower well wall, the line through (−46.919, −9.915) rising 18° toward the centre, mirrored to the +X side and joined by an R40 crest. The crest top is at y 3.27. On the door side the step lies exactly behind the front's wall. On the speaker side it passes 1.495 below the grille's bottom holes; the front's own ABXY-side wall would run through the grille. Near each side edge an R3 run-out on the upper side turns the step square to the edge, which it meets at y −16.28 (−X) and −16.32 (+X). The front's R3 nose isn't used: mirrored to the back, it left a 20° knife-edge of the upper level against the side edge.
- **Levels:** the upper level is the outside face at z −1.0. Below the step, the lower level is at z −0.5, on the rear and the cover alike.
- **Dots:** 147 (91 shell, 56 cover), Ø1.0–2.2, 0.5 deep into the lower level (floor z 0). They use the combo-grips sizing rule on the faceplate's lattice, mirrored, so each one sits behind a front lattice point. They are largest at the bottom corners and fade out over 44. Land ≥ 0.612 to any edge, ≥ 0.956 between dots.
- **Maker's mark:** KG | 2026 (the mark's SVG drawing at 0.56 scale, 11.3 × 5.0), 0.1 deep, centred at (0, −25) on the lower level above the Slot-2 pull. It is cut by the 0.1 mm engraver following the SVG; the model's groove is 0.22 wide and flat-bottomed. **As machined (rear v13, 2026-11-14)** it is cut 0.2 deep with the 0.2×30° engraver, a V groove 0.31 wide at the surface, deeper and darker than the model's [user]; the floor under it is 2.0 thick.
- **Chamfer:** C0.5 on the rear's outer edge at both levels, 281.85 mm of edge [measured]. Notch and opening edges stay square in the model. The cover isn't chamfered. **As machined (rear v13, 2026-11-14)** the CAM also chamfers edges the model keeps square [user]: the step's top edge C0.2, the pull notches C0.5, the volume, headphone and power notches C0.3, the door recess mouth C0.15 and the counterbore mouths C0.2.

**Changed values** (v10 / v6 → v12):

| Feature | v10 / v6 | v12 | Source |
|---|---|---|---|
| Rear outside face | z 0 | z −1.0 upper level, z −0.5 lower level | [model] |
| Floor over the cavity | 1.5 | 2.5 under the upper level, 2.0 under the lower, 1.5 under each dot | [measured] |
| Part height | 12.24 | 13.24 | [measured] |
| Door recess roof (cover seat) | z 2.37 | z 1.67: material added below it; recess 2.67 deep | [measured] |
| Cover | 2.37 thick, z 0…2.37 | 2.67 thick, z −1.0…1.67 (lower level −0.5); step and 56 dots on it | [measured] |
| Hook tabs | z 1.75–2.37 | z 1.05–1.67 | [measured] |
| Hook-slot floors (cut from inside) | z 1.5 | z 0.8, with 1.8 of floor under each slot | [measured] |
| Tab windows under the bridges | open z 1.5…3.0 | open from the slot floor (0.8) to 3.0; top unchanged | [measured] |
| Battery-corner reliefs | from z 2.37 | from z 1.67 | [model] |
| Door tap holes Ø1.15 | z 2.37–6.0 | z 1.67–6.0 | [measured] |
| Cover counterbores Ø3.6 | from z 0, seat z 1.3 | from the lower level (z −0.5), seat **z 0.8**; a k 1.2 head tops out at z −0.4 | [model] |
| Cover under the screw heads | 1.07 | **0.87** (seat 0.8 to the inner face 1.67), on the Ø4.5 door bosses | [measured] |
| Cover screw engagement, M1.4×4 | 2.93 | 3.13 (tip at z 4.8, 1.2 short of the boss top's z 6.0) | [measured] |
| S1 head (top z 3.2) to the cover's inner face | 0.83 | 1.53 | [model] |
| Battery space, cover to board (≈9.09) | ≈ 6.7 | ≈ 7.4 | [model] |
| Case-screw counterbores Ø3.6 | from z 0, 4.4 deep | from z −1.0 (S3, S4, S5, upper level) or z −0.5 (S2, lower level) to the same z 4.4 seat; S1's opens into the recess roof under the cover, as before | [model] |
| Rear / cover volume | 20 655.8 / 4 665.5 mm³ | 26 111.5 / 4 817.2 mm³ | [measured] |

**Checks on v12:**
- **Solids:** both parts are valid, closed solids that read back from STEP as one solid. The dot volume removed equals the sketch's (77.30 rear, 42.40 cover mm³), so every dot is cut and none merged. No overlap with each other or with faceplate v11 or v12, either front.
- **Floors:** every dot keeps 1.5 under it on the shell and 1.67 on the cover, probed through each dot's centre and rim. Over the cavity the least is 1.5. Nothing new falls under 1.2, apart from the cover's counterbore seats (0.87).
- **Walls in the styling layer:** ≥ 0.825 from a dot to an edge or opening, ≥ 0.937 between dots. The only other narrow spots are convex corners: the chamfered back corners, the run-outs, and the 72° tips where the step crosses the door seam.
- **Tool reach:** the tool-reach check (a script, not published, that maps which bit reaches where) passes on the unmarked v12 rear and the cover (rear outside, rear inside, cover outer, cover inner). See [Tools](#tools) for what cuts what. The maps count the 16 Ø1.0 dots as "none" because they are exact fits for the Ø1; they are plunged, as on the faceplate. Left by the tools: at the two run-outs the lower level's chamfer runs into the step wall, leaving 0.22 mm² by 0.45 tall at each. The cover's tab-root corners are as on v6.

## Rear v13: volume channel end
Rear v13 is rear v12 with one change, from the user's note on the v12 print: the volume slider "does not go all the way to the left" and needs 2 mm more [user]. The cover stays v12.

**Why the end stopped it:** the slider plate (1.0–1.2) runs in the 1.4 gap against the outer wall, y −35.094…−33.694. v12's R1.6 end is tangent to the wall at its centre, x −56.194, so a square-ended plate stopped there, 1.6 short of the end's tip [measured].

**The change** [model; the user chose version B]:

| Piece | Geometry | Clearance [measured] |
|---|---|---|
| 1/8" end | 0.46 further out: arc centre x −56.654, tip −58.254, R1.6, z 3.6 to the z 8.9 top | 1.20 to the S1 head pocket (R1.95) at z 8, 1.35 to the bore at z 4: the 1.2 rule. More would break it |
| Corner relief | Ø1.6 at (−57.507, −34.694), z 3.6 to the wall top 12.24 | 0.4 into the outer wall's inner face: wall 2.15 → 1.75. A 0.4 × 1.39 half-round groove runs up that face to the rim, under the faceplate |

- **Result:** the plate's gap is open to x −58.2 (−58.14…−58.30 across it at z 6), right up to the wall: 2.0 more than v12 for a square-ended plate. Where the end arc meets the relief, a cusp 0.008 tall stands on the wall line (x −56.81…−56.65), below print and cutter resolution.
- **Faceplate v12** sits flat on the wall top over the groove (its underside at z 12.24); no lip reaches into it. No overlap with the rear [measured].
- **Machining:** the relief is the Ø1.6×10 PCB drill from the tool list, from the wall top 8.64 deep. Its shank (Ø3.175) passes over the outer wall, so the full flute is needed: the shank starts about 0.9 above the wall top. Drill it **before** the channel's 1/8" pass, so the drill cuts full material and isn't pushed into the open slot. Its point leaves a cone ≈0.5 into the channel floor (4.6 thick there).
- **Built** in Fusion as a stage after the mark, exported, and checked against v12: nothing else changed (sections at 18 heights, v12 − v13 = 13.95 mm³).

## Sliders
Volume and power sliders for rear v13, in its frame.

- **Shape:** a 1.10 **plate** in the 1.4 gap behind the wall, taller than the wall opening, so the wall above the opening keeps the slider in. A **knob** through the opening, 0.6 proud, with a C0.3 face edge. A **carrier** on the inner side, with an open-top slot the switch nub drops into when the board goes on: 0.05 (volume) or 0.095 (power) wider than the nub each side along the travel, down to z 6.0. Its top has a lead-in, 0.5 wider each side and tapering over 1.0, so the nub finds the slot as the board goes down [user, 2026-11-15].
- **Nubs** [photo, fitted to the board holes, RMS 0.14]: VR3 x −43.63…−41.43, tip y −34.30. SW13: centre y 12.635 [photo], 1.31 wide and tip at x 63.806, 3.30 inside the wall's outer face [user, measured; the photo read 1.07 and 63.42].
- **Travel:** volume 6.06 toward −x [estimate, photo]. Power slides +y (toward the hinge) and springs back [manual]; 3.0 is allowed, unknown; at 3.0 the 9.0 knob is 0.09 from the opening's end.
- **Checked** [measured, FreeCAD]: no overlap with rear v13 or faceplate v12 over the whole travel, 0.187 (volume) and 0.287 (power) least to the faceplate. The volume plate's top steps to 9.44 under the faceplate's DC-jack tab.
- **Going in** [user: v1 prints wouldn't go in]: faceplate off, lift the slider over the rib (volume, 1.0) or ledge (power, 2.1), push the knob out through the opening, and let it drop. So the knob must pass under the opening's top while lifted: 3.65–7.85 (volume) and 2.55–6.89 (power); the v3 power plate and carrier run to 9.65. Checked along the whole path [FreeCAD].
- **Unknown:** the nubs' height (z) and both travels; the power nub's x and width are now measured. Print both sliders and fit them with the board before machining.
- **Machining**: in CW614N brass, from a 50 × 40 × 6 bar in a vise, two setups. Cut on 2026-12-03. The layout and how the bar was held: [`cnc/sliders/`](../cnc/sliders/README.md).

## Rear shell v6 — features by area

### Outline, seam and walls
- **Block:** 134.10 × 74.45 to z 13.5365291; a 1.2 lip above the skirt seat at 12.2365291 [model]. The back edge is at y 37.2052566, flush with the faceplate [STEP]. These are the faceplate STEP's own values to 7 decimals; rounder numbers leave 0.00001–0.00004 steps.
- **Cavity:** wall inner faces at x +64.556 / −64.444 and y −35.094 [model].
- **Hinge wall:** top at 9.2365291 (faceplate hinge-wall bottom [STEP]; stock 9.24 [scan]).
- **Hinge corners** (|x| > 46, y > 27.6): no rear material above the floor. This is where the L/R buttons and the faceplate corner blocks sit [scan] [STEP].
- **Corner and S7 reliefs** give the faceplate's tabs and S7 boss clearance [STEP].

### Screw bosses and posts
| Feature | Geometry | Source |
|---|---|---|
| S1, S2 bosses | Ø6.0 to z 8.9 | [model] (stock tops 9.11 / 8.92 [scan]) |
| S3 boss | Ø6.4 to z 8.9, free-standing | [model] |
| S4, S5 bosses | Ø6.0 to z 7.8 | [model] (stock stepped 7.8–8.7 [scan]) |
| Faceplate-boss pockets | Ø3.9 down to z 7.0 | [model] (stock Ø3.85–4.13 [scan]) |
| Screw holes | Ø3.6 counterbore from outside to **z 4.4** (head seat), then Ø1.6 to the pocket floor at z 7.0 (2.6 long). Sized for M1.4×6 | [model] |
| Pivot posts / bores | Ø2.15 bores on the faceplate post axes (41.406, 32.73) and (−41.869, 32.73) | [STEP] |
| PostF | Ø3.6 to z 4.30 at (36.24, −11.32); purpose unknown, kept as in stock | [scan] |
| Slot-2 shield bosses | z 1.5–7.25; left x −32.444…−26.5 (lowered to 6.8 for x < −31), right x 31.2…37.556; Ø1.15 tap drills for M1.4 from z 2.7 at (−29.944, −30.695) and (35.056, −30.695) | [base9] |
| Removed in v4 | P3 boss and pilot, PostR (stock lid-hinge parts; no board hole at either) | [board file] |

### Battery bay and cover
- **Opening:** x −60…−26.1, y −26.8…22.5, R1.6 corners [scan].
  - Its right edge steps in to **x −27.5 for y < −10.8**, with a 45° transition to −26.1 at y −9.4. This matches the stock bay wall, which is at x −27.25…−26.3 and has a lip to ≈ −27.5 above z 5.5 [scan]. So the battery must be ≤ 32.5 wide over that length, as in stock.
  - Corner reliefs start at the recess roof (z 2.37 to v10, z 1.67 in v12) [model], so a square battery corner clears:
    - three diagonal dog-bones, R1.65;
    - at front-left, an R1.7 relief angled 60° away from S1 (centre (−59.150, −25.328)), to keep 0.57 of wall round the S1 pocket.
- **Door recess:** x −61.3…−24.16, y −31.8…23.43, from outside to the roof at z 2.37 [scan] (v12: from z −1.0 to z 1.67, [Rear v12](#rear-v12-raised-floor-and-chevron-back)).
  - Its right edge steps in to **x −26.68 for y < −11.2**, as in stock [scan], with a 45° transition. This keeps the recess clear of the cartridge lane.
  - **S1 sits under the cover** (from rear/cover v6). Its Ø3.6 counterbore opens into the recess roof and lies wholly inside the recess outline. The M1.4×6 head (top at z 3.2) clears the cover's inner face by 0.83 to v6 (2.37), 1.53 in v12 (1.67). Remove the cover to reach S1.
- **Bay walls** (default top z 8.9) [model]:
  - **Right side, y > −9.4:** removed down to z 3.6 (x ≥ −26.5). That leaves 1.2 over the recess. Two exceptions:
    - **Battery connector opening:** between the two lug notches (x −27.1…−22.0, y 3.9…14.15) it is open down to the floor at z 1.5. Stock is open there down to ≈1.7 [scan].
    - **Side wall:** x −26.4…−25.2 (1.2 thick), y −4.0…2.0, at full height z 8.9. Stock stands 9.4 tall here [scan]. The extra 0.3 goes into the bay, which is still 33.6 wide there; the battery has to pass 32.5 at the front anyway. The wall stops at x −25.2 because stock drops to ≈3.8 just beyond it, so something on the board hangs lower there.
    - The side behind the connector (y > 16) stays at 3.6. Stock is only 3.6–4.8 tall there for x > −25.4, and the battery corner relief sits in that corner.
  - **Right side, y < −9.4:** a **lane wall**, x −27.5…−26.5 (1.0 thick, stock ≈ 0.95), top **z 6.3** [scan]. It separates the battery from the cartridge.
    - **Connector end:** for y > −13.6 everything above z 3.6 is removed, over x −27.6…−24.5. Stock has a notch here for the GBA connector's end, down to 3.6–3.7 [scan]. Ours is wider so a 1/8" cutter fits.
    - **Foot:** on the lane side, x −26.6…−25.9, y −33.0…−16.5, up to z 2.4. It stays inside stock's sloped foot (3.1 at x −26.2, 2.45 at −25.9 [scan]), so the cartridge edge clears. The wall's narrowest section to the floor is 0.78. Its ends stop where the cutter can still clear the mouth relief and the pad corner.
  - **Front wall:** y −28…−26.8, at z 6.8 for x −56.2…−26 (clears VR3, VR1, VR2 and SL1).
  - **Back wall:** y 22.5…23.7, continuous above z 3.0 from x −61.5 to −22.4:
    - z 5.4 for x −61.5…−52.0, over the L switch. The height is from the v6 test-fit note; stock is ≈9 there [scan].
    - z 8.9 for x −52 to −32.2.
    - z 6.8 for x −32.2…−22.4, over the charge circuitry.
    - **Over the hook slots** it is a bridge, 0.88 thick over each slot's straight middle (y 22.5…23.38), standing from **z 3.0** to its top.
    - **Tab windows** under the bridges (x −53.4…−48.0 and −37.4…−32.0, R1.6 arc ends, z up to 3.0) are cut from outside through the door recess, in setup 2. They give the cover tabs a 1.5-tall passage above the floor edge (z 1.5–3.0) [user choice]; in v12 the passage opens from the hook-slot floor at z 0.8 to 3.0.
    - **Back step:** one band, y 23.43…24.45, up to z 3.0, from x −60.2. The hook slots cut through it. It ties the wall, which overhangs the cover lip, to the floor. Stock has the same step at 3.0–3.85 [scan]. The left end leaves a 3.5 gap to the side wall, so the cutter fits.
- **Battery lug notches:** left, a 1.0-deep slot at y ≈ 0–5.2; right, two R1.6 bites at y 3.9 and 14.15 [scan positions], now joined by the connector opening.
- **Cover v6:** flat plate 2.37 thick, flush with the floor. **Cover v12:** the same plate 2.67 thick (z −1.0…1.67), flush with the rear's outside face, with the Chevron step and 56 dots, and its counterbore seats at z 0.8 ([Rear v12](#rear-v12-raised-floor-and-chevron-back)).
  - The outline is the recess less 0.1 per side, including the front-right step. That step has an R1.6 inside corner, so the cutter can profile it.
  - Plain outline, no S1 notch. Two M1.4×4 pan-head screws (Ø3.6 × 1.3 counterbores in the cover) at −Y go into the door bosses (Ø4.5 to z 6.0) at (−53.6, −28.6) and (−37.8, −28.6) [model].
    - They sit out at those positions so the cutter fits past both ends of the volume rib.
    - The left boss is joined to the S1 block by a web to z 6.0, with R1.6 where the web meets the block; a separate boss would leave a 0.5 gap.
  - **Hook tabs:** two tabs (5.0 wide, z 1.75–2.37; v12 z 1.05–1.67) at +Y go into the hook slots, which are cut from inside down to z 1.5 (v12 z 0.8).
    - The slots are x −55.0…−46.4 and −39.0…−30.4, y 23.38…26.9, with plain R1.6 corners. They are 1.6 wider than the tab on each side, so the corner radius clears the tab without reliefs.
    - **To fit the cover:** with the front tilted out (up to ≈65°), slide the tabs through the windows under the wall, then lower the front.
- **Battery space:** cover (2.37) to board (≈9.09), so ≈6.7; ≈7.4 in v12 (cover inner face 1.67). Insulate the board side with Kapton and add a foam pad.

### Wall openings
All are U-notches open from the floor edge, cut in setup 2 [model], except the DC notch, which is open to the seam and cut in setup 1.

| Opening | Extent | Top z | Notes |
|---|---|---|---|
| Slot-2 (GBA) | x −26.5…31.2; through the floor to y −33.45 (R1.6 inner corners) | 9.7 [base9] | **Pull notch** through the floor: R20.24 at (0.02, −49.60), x ≈ −12.18…12.22, reaching y −29.36 [scan]. Stock's floor also stops at ≈ −33.75 [scan]. This lets the cutter reach the slot ends from outside. **Mouth reliefs:** Ø3.2 at (−26.5, −33.48) and (31.2, −33.48), z 1.5–9.0, clear the lane wall and boss corners from inside. The cartridge lane inside is floor (z 1.5) from x −26.5, for y < −13.6. Stock: 1.6, with the pad at 3.6 from y −13.5 [scan] |
| Slot-1 (DS card) | x −17.3…17.2 [scan] | 6.9 [scan] | **Pull notch** through the floor: R21.11 at (−0.09, 53.12), x ≈ −10.75…10.57, reaching y 32.01 [scan] |
| Volume | x −51.944…−39.444; through the floor to y −33.694 (R1.6 inner corners) | 9.0 | Rib x −49.694…−41.694, y −33.694…−32.494, top 4.5. The notch is cut flush with its face, which leaves the slider plate (1.0–1.2) a 1.4 gap to the wall. The door bosses sit 3.27 clear of the rib ends so the cutter fits [model]. **Slider channel** behind the notch, floor z 3.6: runs x −57.794…−30.944 with R1.6 ends, 1.5 longer each end than v7 [model, from the test fit; stock ends ≈ −57.7 and −32.1 at y −34.2, scan]. Wall to the S1 boss bore 1.32. **v13:** the left end runs to x −58.254 (arc centre −56.654) with a Ø1.6 corner relief at (−57.507, −34.694), so the plate's gap is open to x −58.2 [Rear v13](#rear-v13-volume-channel-end) |
| Headphone | x 39.9…51.3 to 7.9; x 45.5…51.3 to 9.4 | 7.9 / 9.4 | Floor edge at y −34.9, 0.19 behind the wall face |
| Power | y 6.33…18.57 (floor edge y 7.93…16.97) [scan]; through the floor to x 63.156 | 9.14 [scan] | The notch is cut flush with the ledge face. Ledge inside: x 61.956…63.156, y 8.5…16.5, top 4.5: 1.4 from the wall face for the slider plate [model]. Stock rib x ≈62.8–64.0, top 4.48 [scan]; ours reaches 0.58 from SW13's footprint. **Raised floor** z 2.5 under the slider past both notch ends: x 61.956…64.556, y 0.8…23.6, R1.6 where it ends at the wall [user, from the test fit]. Stock ≈ 2.3 there [scan] |
| DC (charge port) | x −31.5…−21.9 from z 5.3 | open to the seam | Widened for the faceplate tabs [STEP] |
| Hinge "LED" windows | — | — | Closed in v4; they were not for the LEDs |

### Trigger zones
Cleared to the floor (z 1.5) [base9 layout, model geometry]:
- **Right:** x 44…64.556, y 23.4…29, plus x 44…47 up to y 35.4.
- **Left:** x −64.444…−30, y 23.7…28, plus x −47…−44 up to y 35.4, and x < −47 to y 29. Below z 8.9 the corners where it meets the walls are R1.6; above 8.9 they are sharp.

### Speaker
- **Holes:** 40 × **Ø1.6** drilled through, the same drill as the screw clearance holes. They sit in concentric rings around (51.5, 0): a centre hole, then 6 at r 2.85, 13 at r 5.7 and 20 at r 8.55. Each ring starts at +y. The field is Ø18.7 across the hole edges. The closest centres are 2.68 apart [model].
- **Speaker:** stock DS Lite speaker, round. Its seat ring in `LCD Cover.stl` is Ø23.0 inside [scan]. The floor is flat within Ø24 of (52, 1). The position is read from the v3 test-fit notes [assumed].
- **Mount:** none modelled; glue or tape it. In plan, a Ø23 speaker there overlaps SW13, U3 and L1–L3 on the board [board file]; their heights are unknown.

## Fasteners

Screw head types and lengths are [assumed]; check them against your supplier's datasheet.

| Joint | Screw | Rear | Mating part | Engagement |
|---|---|---|---|---|
| Case S1–S5 | **M1.4×6** pan/cheese head, dk ≤ 3.4, k ≤ 1.2 [user choice] | Ø3.6 counterbore from outside to z 4.4 (head 3.2+ below the outside face), Ø1.6 on to z 7.0 | Faceplate boss ends at z 7.29 (S1–S3) / 7.49 (S4–S5); Ø1.15 pilot [STEP], tap M1.4×0.3, 4.9–5.1 deep | 3.11 (S1–S3) / 2.91 (S4–S5) |
| Battery cover ×2 | **M1.4×4** pan head, dk ≤ 3.4, k ≤ 1.2 [user choice] | Door bosses: Ø1.15 drill through (z 1.67–6.0), tap M1.4×0.3 | Cover v12: Ø1.6 clearance; Ø3.6 counterbore 1.3 deep from the lower level (z −0.5), seat z 0.8, so a k 1.2 head tops out at z −0.4. **0.87 left under the head** (v6: 1.07) | 3.13 (tip at z 4.8, 1.2 below the boss top; v6: 2.93) |
| Board → faceplate ×3 | M1.4×3 (board ≈1.0 [assumed]) | — | Faceplate Ø1.15 pilot, 2.3 deep, tap M1.4 | ≈2.0 |
| L/R pivots ×2 | Ø2 × 10 pin | Ø2.15 bore, z 1.2 to 3.28 / 3.67 | Faceplate post bore Ø2.15 [STEP] | — |
| Slot-2 shield ×2 | **M1.4×4** pan head [user choice] | Ø1.15 drill from the boss top (z 7.25) down to z 2.7 (4.55 deep), tap M1.4×0.3 | Shield tab (thickness unknown) | ≈3.6 with a 0.4 tab [assumed] |
| S7 | None | Relief only | Faceplate pilot unused | — |

## Tools

### Machine tools (6)

Tools 1–5 make the rear and cover. The faceplate uses all six. From v12 the rear's and cover's outside also use tool 6 for the dots, plus two tools from the faceplate's Fusion set: the 90° chamfer mill (T7) for the C0.5 edge and a 0.1 mm engraver for the mark.

| # | Tool | Used for | Notes |
|---|---|---|---|
| 1 | **1/8" (3.175) flat end mill** | All milling on the rear (both setups) and the cover: pockets, walls, slots, windows, reliefs, counterbores (Ø3.6), facing | Sets the R ≥ 1.6 inside-corner rule. Facing with it is slow; a larger end mill just for facing would save time but add a tool |
| 2 | **Ø1.6 drill** | S1–S5 clearance (5); cover screw clearance (2); speaker grille (40) | M1.4 medium clearance |
| 3 | **Ø1.15 drill** | M1.4 tap holes: cover bosses (2) and Slot-2 shield bosses (2). Also the faceplate's 9 pilots | ≈64 % thread. Use a cutting tap; a forming tap would need ≈Ø1.25 |
| 4 | **Ø2.15 drill** | L/R pivot-pin bores (2). The faceplate's two post bores are the same size | Set by the Ø2 pin and the faceplate [STEP] |
| 5 | **M1.4×0.3 tap** (cutting, spiral flute for the blind holes) | Rear: 4 holes. Faceplate: 8 pilots (5 case, 3 board) | Tap 3.5–4 deep in the blind shield holes |
| 6 | **Ø1 mm flat end mill** | Faceplate rest-machining after the 1/8", and the 147 dots on rear and cover v12 (Ø1.0 ones plunged, larger ones by a small helix). On the faceplate it cuts:<ul><li>R0.5 inside corners, including the D-pad opening, the lens recess and the 2.0-wide L/R slots;</li><li>the Ø2.0, Ø2.4 and Ø2.7 holes and sockets, by helical interpolation;</li><li>the channels narrower than 3.2 mm.</li></ul> | It has a 3 mm flute, and spots that can't reach are modelled solid. That includes the screen pocket's corners, which stay ≈R1.6 ([open item 10](#open-items-to-check-on-the-next-print)). Assumes a Ø3.175 shank from 3 mm up [assumed]. Keep its passes light [user choice] |

**Front test cut tools** [G-code headers]: the 2 mm combo-grips test also used Ø6 flat end mills (2-flute, 3-flute DLC, 1-flute downcut DLC) for the large areas, a 90° Ø6 chamfer mill and a 0.1 mm 90° chamfering bit, with the 1/8" and the Ø1 × 3. This records what the test used; the list above is unchanged.

### Faceplate in 6082: Fusion job (7 tools)
For the aluminium faceplate the user picked these from their tool library [user]. The faceplate's threads are milled, so it needs no tap. Its pivot bores are drilled Ø2.1, because the library has no Ø2.15.

| T | Tool (its name in the tool library) | Used for |
|---|---|---|
| 1 | Ø6×18 3F (DLC) | Facing and adaptive roughing |
| 2 | Ø3.175×12 1F Upcut (DLC) | Rest roughing, walls, outline groove and release, the step under the band, channel mouths, dowel holes |
| 3 | Ø1×3 S3.175 1F Upcut 38L (DLC) | Ø1 rest machining and the 132 dots |
| 4 | Ø1.15 Drill S3.175 PCB | The 9 pilots. **Flute length unknown:** the pilots go 5.4 deep, so measure it |
| 5 | M1.4×0.3 Thread Mill 4.4 reach (DLC) | 8 threads, 3 radial passes: case ×5 4.0 deep, board ×3 2.0 deep |
| 6 | Ø2.1×12 Drill S3.175 (TiN) | The 2 pivot bores (the Ø2 pin then has ≈0.1 clearance), and the light hole, drilled through |
| 7 | 90° Chamfer Ø3.175 | The C0.5 top edge and the mouth chamfers |

Feeds:
- Adaptive operations use the tool library's computed slot-safe adaptive suggestion (untested).
- The Ø1 runs at 92 mm/min adaptive with a 1 mm stepdown; the dots use its slot-safe row.
- The rest use each tool's Aluminium row. For T2 that is Makera's factory preset, not a Carvera Air slot-safe value ([open items](#open-items-to-check-on-the-next-print)).

### Hand tools
- Tap handle for the M1.4 tap.
- Screwdriver for M1.4 pan heads (usually Phillips #00, or the drive your screws come with).
- Deburring tool, for the counterbores and hole edges.
- The faceplate is located on the Carvera Air's own 4 mm bed pins (holes 17 and 32) through dowel holes in the sheet's waste frame ([machining plan](#machining-plan)).

### Hardware to order

| Item | Qty | Where |
|---|---|---|
| M1.4×6 pan head | 5 | Case screws S1–S5 |
| M1.4×4 pan head | 4 | Battery cover (2), Slot-2 shield (2) |
| M1.4×3 pan head | 3 | Board → faceplate |
| Ø2 × 10 pin | 2 | L/R button pivots |

Screw heads need dk ≤ 3.4 and k ≤ 1.2. Check against your supplier's datasheet [assumed].

### Faceplate v6 (adapted gb9k)
The downloaded faceplate was designed for printing [STEP, checked 2026-11-03]:
- no inside corners rounded;
- 99 inner-side spots the 1/8" can't reach;
- two slots narrower than 1 mm;
- a hidden 0.2 gap;
- two 45° tooth faces.

Faceplate v6 is that file adapted for the tools above:

| Change | Where | Why |
|---|---|---|
| **R0.5 on 80 inside vertical corners** | Everywhere on the inner side; the D-pad opening's 8 arm-end corners; the lens recess's 4 corners on the front face; the L/R slots | What the Ø1 mm cutter leaves [user choice: Ø1 mm end mill for the D-pad, R0.5 for the lens recess] |
| **16 corners left sharp in CAD** | Hinge-strip rib corners (4); one screen-pocket corner and three 0.15 steps on its sides; start/select web corners (2); a few front-skirt corners near S1 and x ±36 | The kernel can't round them (tiny neighbouring faces). The Ø1 mm cutter leaves R0.5 there anyway; all are hidden and none mates with anything. v9 adds two more beside the D-pad, at (−48.244, −5.595) and (−54.494, 13.155), because their rounds crashed Makera CAM |
| **Slot fill by the D-pad well** | x −63.2…−61.9, y 0.9…6.66, z 10.54–12.09 | 0.13–0.7 gap between the well's outer ring and the left wall, narrower than any cutter. Filled at the ring's own height; clears the board |
| **Slot fill by S4** | x 32.7…33.96, y 30.62…32.79, z 10.09–12.24 | 0.7 gap between a board-support rib and the S4 boss. Filled at the rib's height (the board face) |
| **Hidden gap filled** | ABXY centre, 5.1 × 5.1, z 12.24–12.44 | Enclosed void no cutter can make |
| **L/R post webs** | Between each pivot post and the fork in front of it (the fork carries the 2.0 notch): R x 39.56…43.71, L x −43.94…−39.79. From the fork's back face (y 29.3053) to the post, tangent to it; z 8.0365 (post bottom) up to the plate | The 1.25–1.33 gap there was 4.05 deep, too deep for a 3 mm-flute Ø1. Filled to the post's own bottom, so fork, web and post are one block the 1/8" cuts. The fork's 2.0 notch (z 5.34–7.24) and the pivot bore are unchanged [user choice: redesign the L/R slots] |
| **Square teeth** | The two teeth by the charge port: x −31.24…−30.59 and −23.19…−22.54, down to z 8.14 | The 45° faces are replaced by vertical ones at the slopes' midpoints, so the plug opening is unchanged at mid-height. Inset 0.05 from the strip's faces |

**Holes, unchanged:**
- Ø1.15 ×9: drill.
- Ø2.15 ×2: drill.
- Ø2.0 ×5, Ø2.4 and Ø2.7: Ø1 mm end mill.
- The Ø0.7 "dimples" in the original face list don't show from either side and don't affect machining.

**Checks:**
- Valid, closed, STEP round trip OK: 421 faces, 9 765.9 mm³ (original 9 688.9).
- Rest of the build: it still only touches rear v6 at the seat (0.00003) and is 4.86 clear of the cover.
- Reachability with Ø1 mm (unlimited reach): nothing left but drill-hole rims and the 16 corners above.
- Reach with a 3 mm-flute Ø1 on a Ø3.175 shank: 29 spots on the inner side are left short. Only the screen-pocket front corners might matter (they need 4 mm reach). The rest are hidden webs round the bosses and posts. They clear the rear by ≥1.39 and the board face by ≥0.20, and sit on no button-side part [model].
- Board: no material in the board's space.
- Fit on rear v6: lip gap 0.100 all round; face, seat, hinge and back face exactly flush [model].

## Machining plan

**Faceplate** [user]:
- **Stock:** 10 mm 6082 aluminium sheet, 200 × 100.
- **Part:** combo-grips v11 (`models/ds-lite-macro-faceplate-v11.step`), 134.10 × 74.45 × 9.20. That leaves 0.80 in z for facing both sides, and about 33 a side in X and 12.8 a side in Y.
- The height is 8.2 + `lens_t` (1.0 assumed). A lens up to 1.8 thick still fits the stock, with nothing left for facing.
- **Programmed in Fusion:** archived as [`cnc/faceplate/fusion/faceplate-v11-combo-grips.f3d`](../cnc/faceplate/fusion/faceplate-v11-combo-grips.f3d), posted with a local `Carvera.cps` post processor. **First sheet, 2026-11-08:** setup 0 is done (Ø4.05 cut plus Ø4.10 recut). The faceplate was then machined from this job. The job runs on the v11 body (a root body "faceplate v11"; v10 is kept hidden). The posted G-code files are not published. Fusion for Personal Use posts one tool per NC file.
- **Setup 0, dowel holes:**
  - The sheet goes against the L-bracket, with its corner at Anchor 1 (0, 0). No pins under it.
  - T2 cuts four holes through. Positions in the inside-up view, from the sheet's front-left corner: A (11.5, 71.75), B (188.5, 28.25), C (11.5, 28.25), D (188.5, 71.75).
  - **Size:** Ø4.10 with a spring pass, through to 1.0 below the sheet (Z −11.0).
    - On the first sheet, Ø4.05 [user] came out tight: the left two holes didn't break through, and the pins barely went in. They were recut at Ø4.10 in place [user].
    - S0 01 now cuts the same as that recut.
  - **Before the next sheet:** measure the sheet's thickness at both ends, deburr the holes on both faces, and check that the pins slide in. Exit burrs on the bottom face are the likely reason the first sheet sat 0.17 high at one end.
- **Setup 1, inside up:**
  - The sheet sits on bed pins 17 and 32 through A and B.
  - **The spoilboard drawing is turned 180° from the real bed** [user, 2026-11-08]: its top right is the real bottom left. Hole numbers and coordinates taken from it are rotated.
    - In the real bed's frame, from its front-left corner, the pin midpoint is about (96, 74.25).
    - The sheet then spans x −4…196: 4 past the board's left edge, where the L-bracket at Anchor 1 sits. The bracket must be off for setups 1 and 2.
  - **XY zero is the centre of the four dowel holes**, which is the program's origin (model (0.056, −0.0194)). It is the pin midpoint only if the pins sit exactly in the holes' places, and the raw sheet's centre only for an exact 200 × 100 sheet pushed fully into the bracket.
    - **Find it from the two holes that are not on pins:** C and D in setup 1, A and B in setup 2. Probe each with `M461 X3 Y3` (3D probe, community firmware) and take the midpoint of the two centres it prints in machine coordinates. Set it with `G10 L2 P1 X… Y…`.
    - **Probe each hole twice,** turning the spindle 180° by hand between the two, and average them. The user's probe reads 0.017 off the spindle's centre line, and the flip would double that in Y.
    - **First sheet, setup 1** [user, 2026-11-08]:
      - C read (−295.966, −165.763) and D (−118.977, −122.306): 182.266 apart (182.267 nominal), turned +0.014°.
      - The 180° test on C moved its centre by 0.017 in X and 0.030 in Y; at the same angle it repeated within 0.014.
      - Corrected origin: `G10 L2 P1 X-207.484 Y-144.050`.
    - **Checks:** the two holes should be 182.27 apart (177.0 in X, 43.5 in Y), with the sheet turned no more than ±0.05°.
    - **Why:** it doesn't depend on the sheet's size, its sawn edges or its play on the pins, and it is the line the flip mirrors about.
    - The frame holes stay until the release, so re-probe them after any remount.
  - **Z0** is the raw top, on the lower of the two end strips (X ±89, Y 0 from the origin), outside the faced area (S1 01 faces to about X ±78, Y −44.7…+42.3).
    - **Probe both ends** with `G38.2` and compare. In this firmware it takes a relative distance: `G38.2 Z-5 F300` searches 5 mm down from wherever the probe is. Then `G91 G0 Z1`, `G90`, `G38.2 Z-5 F50`, and `M114` to read Z.
    - **Shim the low end** with paper (≈0.09 a sheet) until the two ends are within about 0.03, then set Z0 on the lower one (`G10 L20 P1 Z0` at the touch point). The tilt doubles across the flip, so it is the main source of a wedge-shaped part.
    - **First sheet**:
      - The right end read 0.173 higher, with even thickness, so the cause was under the sheet.
      - One sheet of paper under the left end brought it to 0.083; the user kept that.
      - Z0 is on the left top: `G10 L20 P1 Z80.530`, set at Z80.6.
  - Operations, in order:
    - face the part area 0.4 (T1);
    - adaptive rough (T1);
    - adaptive rest (T2);
    - outline groove 8.5 deep (T2);
    - the step under the band, from the groove side (T2);
    - walls (T2);
    - 9 pilots (T4);
    - 8 threads (T5);
    - pivot bores (T6);
    - the light hole, drilled Ø2.1 through (T6);
    - Ø1 rest (T3). It comes last, so it finds every hole already open.
  - **Through-openings** (S1 02, S1 03) go to stock bottom −0.4, about 0.25–0.4 into the spoilboard on a 10.15 sheet. The light hole (S1 11) goes to −0.8 so the full Ø2.1 passes the front face. Both were −0.1 until the sheet measured 10.15.
- **Setup 2, front up:**
  - Flip the sheet front to back, so C and D drop onto the same pins. XY zero is the same.
  - **XY:** probe the open holes A (now front left) and B (back right) at 0° and 180°, and set the midpoint with `G10 L2 P1`.
  - **Level:** probe the sheet's top at both ends, as in setup 1, and shim with paper. On the first sheet, setup 1's faced plane took 0.40 at the left end and 0.48 at the right, so the raw top must read about 0.08 lower on the right (±0.03) for the faced plane to sit level and the part to come out parallel. On a sheet levelled to within 0.03 in setup 1, level the top the same way.
  - **Z0 = spoilboard top + 10.00. Don't probe the sheet:** the origin is over the window, which is open by then. Touch the spoilboard beside the sheet, at the left end, and set `G10 L20 P1 Z-10`, plus how far paper under the left end actually raised it, measured by probing the top with and without it. Paper compresses under clamping, so don't work it out from the number of sheets. The front then lands at the right height whatever the sheet's real thickness. Never touch it through a window: S1 02 and S1 03 cut 0.25–0.4 into the spoilboard there.
  - Operations, in order:
    - face the part area 0.4 (T1);
    - adaptive rough and rest (T1, T2);
    - the channel mouths (T2);
    - walls (T2);
    - the 132 dots (T3);
    - Ø1 rest (T3);
    - chamfer (T7);
    - release from the front to −2.5 (T2).
  - The release leaves 6 tabs, 3 wide and 0.5 thick at nominal: front and back at x ±40, left at y 25, right at y 26.5. Break them by hand.
- **Clamps:** go on the raw frame; no operation passes over the pins.
  - **Setup 0:** almost anywhere.
  - **Setups 1 and 2:** only strips about 9 mm wide at the two short ends are safe for normal clamps. The facing pass (part + 5 mm) comes within 4.8 of the front edge and 7.8 of the back. The user judged that enough, so the facing stays as it is.
- **Linking:** the adaptive passes stay down between regions, and retracts are 2 mm above the stock. Fusion for Personal Use posts rapids at the cutting feed, so every retract costs time.
- **Ø6 adaptive roughing (S1 02, S2 02):** 12 000 rpm, F800, ramp 180, 3 mm axial, 0.72 mm radial, with hand lubrication (isopropyl alcohol or WD-40) every few minutes and pauses to clear chips [user]. The first version, F550 with 6 mm passes run dry, tripped the spindle alarm after 13.7 min, with a hot part and aluminium welded into a flute.
- **1/8" adaptive rest (S1 03):** 12 000 rpm, F300, ramp 48, 3 mm axial, 0.381 mm radial, lubricated like the Ø6 [user]. It cuts well on the machine [user].
- **Air moves:** S1 05, S1 12, S2 02, S2 03, S2 04 and S2 08 start each ramp 0.5 mm above the floor. After posting, a script (not published) raises moves wholly above Z+0.5 to F1000 in S1 05, S1 08, S1 12 and S2 08. Re-posting those loses that, so that script and its verifying script must be run again.
- **S1 12 split [user]:** S1 12a (Ø2×8, T8) runs before S1 12b (Ø1). 189 min against 182 for the single path, but the Ø1 cuts for about half as long and less is left above the model.
- **Ø1.15 drilling (S1 07):** 12 000 rpm, F120, 0.2 mm pecks, full retract and a 1 s pause after every peck, lubricated. It passed 11 of 11 test holes after a dry run snapped the drill [user]. The pause is added after posting by a script (not published), so re-posting needs that script again.
- **Threads (S1 08, S1 09):** three passes at orbit radius 0.122 / 0.152 / 0.175 mm, set by a script (not published) after posting. Tested on one scrap hole: the screw fits, a bit stiff the first time in [user].
- **Time:** about 13.8 h of cutting by G-code path ÷ feed, plus tool changes and setting up.
  - Setup 1 is ≈ 11.0 h and setup 2 ≈ 2.7 h.
  - The inside Ø1 rest is 182 min of that (369 on v10).
- **Safe on v10 and v11 alike:** S1 01 (inside facing) and S1 04 (outline groove). Each was replayed alone against both models: no cut into either part, and no sideways rapids in material.
  - Everything else in setup 1 cuts into or round the webs.
  - The sheet can come off the pins in between: XY is relocated by the pins, and Z0 by touching off on the raw frame.
- **Checked:** the posted G-code was replayed against the STL, and an independent agent reviewed the whole job.

**Rear** (written for v6; heights from before the lip was removed):
- **CAM:** Fusion job in `cnc/rear/` from a 200 × 100 × 15.47 block; run order in [`cnc/rear/operations-checklist.md`](../cnc/rear/operations-checklist.md).
- **Stock:** 15 mm aluminium; the part is 13.24 tall (v12).
- **Setup 1, interior (+Z):** cavity, bosses, webs and pockets, skirt seat and lip, hinge top, DC notch, faceplate reliefs, pivot bores, shield pilots, trigger clearances, bay-wall clearances and corner reliefs, battery-connector opening, lane connector notch and foot, bay back step, volume rib, power ledge, cover hook slots, Slot-2 mouth reliefs.
- **Setup 2, exterior (−Z):** face the floor (z −1.0 in v12); the Chevron lower level (1/8"), its 91 dots (Ø1) and the C0.5 outer edge (90° chamfer mill) on both levels, then the mark (0.1 mm engraver, from the SVG); door recess and battery opening; hook-tab windows (through the recess); counterbores and Ø1.6 holes; Slot-2, Slot-1, volume, headphone and power U-notches; lug notches; door tap drills; speaker holes.
- **Cover:** profile, tabs, Ø1.6 holes and Ø3.6 counterbores, all from its outside face; in v12 also the lower level and its 56 dots, cut on the same datum as the shell so the step lines up across the seam.
- **Tools:** see [Tools](#tools). Everything milled uses the one 1/8" end mill.
- **Drills (hole by hole):**
  - **Ø1.6, 5 holes:** S1–S5 clearance, from the counterbore floor (z 4.4) to the pocket floor (z 7.0), 2.6 long.
  - **Ø1.15 tap drill (M1.4×0.3), 4 holes, then tapped:**
    - 2 door holes, drilled from outside through the bosses (z 2.37–6.0, 3.63 deep, open at the top; v12 z 1.67–6.0, 4.33 deep).
    - 2 shield pilots, from the boss top (7.25) down to z 2.7, 4.55 deep (blind; tap 3.5–4 deep).
    - **Ø1.15 chosen** [user]: ≈64 % thread, kinder to the fragile M1.4 tap than the nominal Ø1.10 (≈77 %), and plenty in 6061 with ≈2D of engagement. It matches the faceplate's own pilots (1.15 [STEP]), so one drill serves every M1.4 tapped hole. A thread-forming (roll) tap would need ≈Ø1.25 instead.
  - The Ø1.6 drill also does the 40 speaker-grille holes, through the floor (1.5 to v10, 2.5 in v12), and the cover's 2 clearance holes.
  - **Ø2.15, 2 holes:** pivot bores, from the post tops down to z 1.2, 2.08 deep (R) and 2.47 deep (L).
  - The feature values in ScanRuler run 1 mm past the faces (e.g. door taps z −1 → 6, shown as 7). They are not hole depths.
- No undercuts on the rear or cover: every face is reachable from +Z or −Z. Checked with the cutter-reachability check on each changed area.

## Rule exceptions
- **S1 counterbore to the battery bay's front-left corner:** ≈0.75 wall over z 2.37–4.4, from the deeper counterbore for M1.4×6. Full boss above.
- **S1 pocket to front-left battery relief:** 0.57 wall over z 7.0–8.9.
- **Left shield-boss pilot:** 0.52 wall over z 6.8–7.25, where the SL1 clearance clips the boss.
- **Speaker hole webs:** 1.075 at the narrowest. It's a grille.
- **Lane wall:** 1.0 thick (stock ≈ 0.95 [scan]). Thicker would either narrow the battery bay or push into the cartridge lane. The front-right corner relief thins it to ≈0.5 locally. Its narrowest section to the floor, through the new foot, is 0.78; a wider foot would rise past the stock profile into the cartridge edge.
- **Back-wall bridges over the hook slots:** 0.88 thick over each slot's straight middle, from z 3.0 up. The thickness is set by the bay opening (22.5) and the slot edge (23.38, 0.05 past the recess edge so the slot's corner arcs cross it cleanly). Held at both ends by the full wall.
- **Battery corner reliefs:** they leave ≈0.7 of the 1.2 bay wall locally next to the back-left relief.
- **Lip:** 1.2 thick, 1.30 tall above the seat. Use light finishing passes.
- **Small lands from overlapping features** (0.14–0.29), all machinable:
  - Headphone floor edge.
  - Door tap / bay front wall.
  - Right lug notch / recess.
  - Right trigger cut / back wall.
- **Cutter leftovers the model doesn't show** (found by the reachability check; all harmless):
  - a ≈0.9 blend at the lane-wall foot's back end, inside stock's slope;
  - a small fillet past the back step's left end (z ≤ 3.0, inside stock);
  - two-cell rims on relief arcs.
- **Faceplate corners that were sharp in CAD,** including (−48.244, −5.595) and (−54.494, 13.155), are now filled to about what the Ø1 leaves, with plain extrudes rather than rounds.
- **Small Ø1×3 leftovers the faceplate model doesn't show:** 11 remnants of 0.016–0.069 mm² beside the reach fills, up to 1.80 tall, hidden on the inner side. About 0.5 mm² in all. The kernel refused further fills there.
- **Four start/select corners** stop 0.027 below the lower pocket's floor (z 11.31 against 11.3365): the join fails at that face.
- **Ø1×3 leftovers in the Fusion job** [stock check]: all on the hidden inner side.
  - About 10 mm² next to S4 toward the right pivot post, up to 3.85 thick.
  - About 10 mm² next to each front-corner case boss, up to 2.95 / 1.90.
  - 1–6 mm² spots behind the pivot posts and along the hinge strip, 1.2–1.9 thick.

  This disagrees with the tool-reach check's maps (0.39 mm²); not resolved.
- **Mouth chamfer ends:** about 2 mm at each end of the four channel-mouth chamfers stays sharp, because the V-bit can't get into the corner. Break them by hand.
- **Pivot bores:** drilled Ø2.1, not the modelled Ø2.15. The drill point goes 0.6 past the flat bottom, leaving 1.7 below the face.
- **Light hole:** drilled Ø2.1 through with T6 [user]; the STEP still says Ø2.004.
- **Cover v12 under the screw heads:** 0.87, below the 1.2 floor rule. The counterbore seat moved down 0.5 with the lowered face, so the pan heads don't stand proud. The ring is clamped on the Ø4.5 door boss.
- **Rear v12 styling lands:** dots keep ≥ 0.6 of land (the faceplate's rule), not 1.2. The least is 0.825 to an edge or opening and 0.937 between dots. They are 0.5 tall, in the outside layer only.
- **Rear v12 step corners:** the step makes 72° convex tips where it crosses the door seam (shell at x −24.16, cover at x −61.2). At each run-out the lower level's chamfer meets the step wall and leaves a 0.22 mm² nub, 0.45 tall. Break both by hand.

## Open items (to check on the next print)
These items were written while the parts were being printed and machined. Since then every part has been machined, and the machined console is assembled and works. The list is kept for the points that were never checked one by one.

Rear v10 and faceplate v10 are printed, and the faceplate is final [user]. Rear and cover v12 are printed and work, apart from the volume slider's travel (items 15, 16); rear v13 isn't printed. The faceplate items below (9–12) weren't reported one by one, and nothing was reported on the rear print yet.


**Faceplate machining notes**:
- **The sheet has to be ≤ 10.1 thick everywhere and lie flat.** Setup 1's through-cuts stop at Z −10.1 from the top. Setup 2 doesn't cut that deep, so a thicker sheet leaves a skin in the window and the button holes.
- **T2 slotting feeds: kept on Makera's preset** [user, 2026-11-08]. The groove, dowel holes, walls and release run at F500, stepdown 0.2, rather than the tool library's slot-safe F140, plunge 48, stepdown 0.15, which would take the groove from 38 min to about 2.9 h.
  - The dowel holes ran at this preset on the first sheet without trouble.
  - Dry, the 8.5-deep groove is still the most likely place for a 1/8" to break.
- **Ø1 in deep, narrow pockets, dry (filed for later)** [user]: assess it once the model changes below are decided.
- **Ø1 time:**
  - **Done:** the CAM-only fixes (P0) and the Ø2.1 drilled light hole (M3) [user].
  - **Model changes on the hidden inside face** [user]:
    - **Done in v12:** M2, the webs at both front-corner case bosses, the pocket in front of S4, and behind both pivot posts. The Fusion job is on v11: 16.4 h, down from 17.9.
    - **Not done** [user]: M1 (the x ≈ 37.6 channel), M4a (the ABXY ring corners, which the buttons need) and M4b/c (the x ±62 gaps).
  - **L/R buttons behind the posts: confirmed.** The pivot webs bring the faceplate down to z 9.2365 at y 34.7…35.5, behind each post, and the printed v11 prototype works [user].

1. **GBA cartridge, connector and battery at the stepped corner:** the lane wall now stops short of the GBA connector's end, and a foot sits along its lane side. Check that the connector seats, a cartridge slides fully home, and the battery still drops in past the narrower front-right corner.
2. **Sliders:** both ledges now leave 1.4 for the 1.0–1.2 slider plates. Check they slide freely and stay in. The notches are still open from the floor edge (stock and base9 keep the wall below the slot).
   - The power ledge now reaches 0.58 from SW13's footprint, past stock's rib. Check the switch body clears it.
3. **Battery connector and cover:**
   - Check the connector now seats in the opening between the lug notches.
   - Check the restored side wall (y −4…2) clears the parts beside it.
   - Check the cover goes in through the tab windows under the wall bridges (rear v6).
   - Check S1's head clears the cover's inside face (0.83 expected).
4. **Volume slider vs the bay front wall:** the wall face is still at y −28.0, 0.68 from VR3's footprint. Its top is now 6.8, below anything the stock shell lets VR3 reach (7.57 [scan]). Check on the print.
5. **Speaker:** confirm that (52, 1) is where it sits, and pick a mount.
6. **Component heights:** still unmeasured; only the stock shell bounds them.
7. **L/R button sweep:** not measured on the buttons themselves. The back step under BUT_L is at 3.0, within stock (3.0–3.8 [scan]); the wall over the L switch is 5.4, from the test fit.
8. **Shield tab thickness:** M1.4×4 assumes a ≈0.4 tab. Check the screw doesn't bottom in the 4.55-deep hole. PostF's purpose is still unknown.
9. **Faceplate v6 fit:**
   - D-pad: check its arm ends clear the R0.5 corners of the opening.
   - Lens: cut or order it with corners R ≥ 0.5.
   - Screen module: check its corners clear the R0.5 corners of its pocket.
   - L/R buttons: check their parts in the forks' 2.0 notches. Also check that nothing on them rises above the post bottoms (z 8.04) between fork and post: that gap is now filled.
   - The two square teeth by the charge port still let the plug in.
10. **Screen-pocket corners with the 3 mm-flute Ø1:** modelled solid to what the bit leaves, so they stay ≈R1.6 instead of R0.5. Check the screen module's corners clear that [model].
    - **Reach fills generally:** none reaches below the board face inside the board outline (lowest there z 10.29). Heights of button-side parts aren't known, so check the board still seats.
    - **Rear reach fills:** bounding boxes come close to BUT_L, P.1, SL1 and VR2 in plan. The fills only hug existing walls, but check those parts still seat.
    - **Rear v10 test-fit changes:** check the volume slider's travel, the power slider's height against the z 9.14 notch ceiling, and that cartridges pull out easily.

11. **Rear v10 / faceplate v10 (no lip):**
    - Look at the side and front seam: the faceplate's edge now meets the rear wall top in a flat joint at z 12.24.
    - Check the faceplate sits square: with no lip, the screws and the inner walls locate it.
    - The faceplate's side notches are filled, but the 0.4 gap at y 27.6…28.0 below the seat (rear's end to corner block), and the rear's R0.5 corner beside it, are unchanged. Check they look right under the now-straight faceplate edge.
12. **Lid lens:**
    - Measure its thickness and set `lens_t` to it. Everything (face height, recess depths) follows.
    - Cut it to fit the 70 × 54.5 R0.5 recess, about 69.8 × 54.3 (0.1 clearance a side), centred on its screen area. The lid's own window is 68.4 × 53.0 [scan]: bigger than the 63 × 48 hole, so any printed border on the lens sits within the 69 × 54 piece but may show inside the 3 mm border.
    - Check the 63 × 48 hole shows the whole picture. It is 2.8 / 2.5 smaller a side than the stock window; the screen's active area isn't measured.
    - The device gets `lens_t` thicker overall.
13. **Lens ledge 0.30 (v11):** the ring between the lens recess and the window is 0.30 thick over 791 mm², from gb9k's skin. The options for the next faceplate were to lower the screen-pocket ceiling, raise the face, or use a thinner lens. **Decided** [user], 2026-11-10: LCD measured at 2.6 above the board face, designed for 2.7; `lens_t` 1.0. **Done in faceplate v12**: the screen-pocket ceiling is 0.35 lower, at z 12.8865 (2.80 above the board face), for a **0.65** ledge. The face and front are unchanged. Not printed; the Fusion job is still on v11, which is unchanged.
14. **Rear: Ø2×8 reach at the Slot-2 mouth reliefs:** from inside, the reliefs need 10.74 of reach from the seat, and the Ø2×8 has an 8 flute. Unchanged from v10; noted in the check of the raised-floor base model, which re-derived the reach table on the raised floor. To be solved in the rear's CAM.

15. **Rear and cover v12**:
    - On the print: the Chevron step lines up across the cover seam; the cover screws sit below the lowered face; the cover still goes in through the tab windows; the battery has its 0.7 extra room.
    - The look itself: the user hasn't seen it printed or cut.
    - **Printed** [user, 2026-11-11]: "works well", apart from the volume slider's travel, fixed in v13 (item 16). The other points above weren't reported one by one.
16. **Rear v13**:
    - On the print: the volume slider reaches its left end. If it still falls short, the stop is elsewhere (the notch end at x −51.944, or the switch itself).

## Review history
- v4 had an independent review, and its findings were acted on.
- The cartridge-lane fix followed, with cover v3.
- Then came the concentric speaker grille.
- v4 was test-printed and fixed as v5. v5 also had an independent review, with fixes after it.
- v5 was test-fitted, which led to rear v6. The screw, tap-drill and S1 decisions, the tool reduction and the faceplate tooling check date from then.
- The faceplate's Fusion CAM job had an independent review: an agent with read-only access to the job, its G-code and the model. Its findings were fixed.
- Faceplate v11's webs had an independent review against v10, the rear and the board data.
