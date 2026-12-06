# Lessons from machining the faceplate and the rear

The first aluminium faceplate (v11, combo-grips front) was machined from a 200 × 100 × 10.15 mm 6082 sheet on a Carvera Air, in three setups on dowel pins, between 2026-11-08 and 2026-11-10 [user: "Faceplate machined successfully"]. The toolpaths were programmed in Fusion (Personal licence) through its MCP, and checked and post-edited by Claude (an AI assistant), with the owner at the machine. Claude wrote these notes, so "the user" on this page means the owner. The scripts and G-code files the notes mention are not published.

This page collects what that job taught about planning CNC toolpaths this way. The [rear v13](#rear-v13-2026-11-11-to-11-14) followed with the same method, and its section adds what that job taught. Both feed the next parts: faceplate v12 and the battery cover.

**On this page:**
- [What worked](#what-worked)
- [What went wrong](#what-went-wrong)
- [Checklist for the next part](#checklist-for-the-next-part)
- [Tools and scripts](#tools-and-scripts)
- [Rear v13 (2026-11-11 to 11-14)](#rear-v13-2026-11-11-to-11-14)

## What worked

- **Replaying posted G-code against the model.** Fusion's simulation isn't reachable through the MCP, so every posted file was replayed against the STL on a 0.05 mm grid, both in sequence and against the final shape. This measured:
  - S1 03's air time (52 %);
  - the thread mill's shank clearance (0.36 mm at the worst hole);
  - that S1 07–09 could run before S1 05–06;
  - the slivers between the Ø2 and Ø1 rest paths;
  - and the hand-written skim, maker's mark and chamfers before any of them ran.
- **Reading the firmware source** (community firmware 2.2.0c) for exact behaviour, instead of guessing:
  - `G4 S` takes whole seconds only;
  - `G38.2` searches a relative distance;
  - Pause and Resume restart the spindle and drive straight back to the paused position;
  - a played file only prints probe results when started with `play … -v`.
- **Test cuts in scrap before the real ones.** The Ø1.15 snapped on the first dry test hole. The next 11 lubricated holes and a thread test in one of them (R3) passed before the part, or the only M1.4 thread mill, was put at risk. Every test spot outside the part is recorded.
- **Post-edit scripts, each with its own check,** to work around what Fusion Personal and its chamfer operation can't do (see [Tools and scripts](#tools-and-scripts)).
- **Measurements from the machine setting the numbers:** the thread mill's reach, the sheet thickness, probe readings and the controller log. Path ÷ feed proved a good estimate: S1 05 ran in 70 min against 68 predicted.
- **Lubrication.** Both failures were dry cuts: the Ø6 spindle alarm in S1 02 and the snapped Ø1.15. Nothing failed once lubricated.
- **The feed override as a live adjustment,** instead of editing and re-posting files.
- **A run checklist** ([`cnc/faceplate/operations-checklist.md`](../cnc/faceplate/operations-checklist.md)) ticked as each operation finished, with the controller's log to confirm what ran.
- **The user at the machine as the sensor.** The vacuum shoe snagging, the foil on the back edge, the flimsy lens ledge, the clamps in the way and the chamfer being cut before the outline all came from what the user saw.

## What went wrong

| What happened | Rule for next time |
|---|---|
| A Ø2 pre-cut before the Ø1 rest was estimated to save 13 min. The generated paths took 7 min longer, because the Ø2 path was 52 % air | Generate the path and measure it before promising a saving |
| The lens ledge is 0.30 thick, inherited from gb9k's skin over the screen pocket. It was recorded in the docs but never judged for strength, and only noticed mid-cut | Map the part's minimum thickness (zmax − zmin) before posting, and report anything under about 0.8 mm. Fixed in v12 |
| A `G53 G0 Z-86` to put the probe into a dowel hole sent it to the bed. The machine Z of touches had shifted about 15 mm, most likely when the probe was reseated in the collet | Give probe approach heights in work Z, and stop a few mm above the part to look first |
| S1 03 (from the part side) and S1 04 (from the groove) met on the outline with 0.0015 mm of overlap and left a foil up to 3.9 mm tall. Removed by a hand-written Ø2 skim | Make cuts that meet on a line overlap, or overrun one of them into air |
| The C0.5 chamfer was posted as one 0.7 mm pass, cutting metal on both sides because the frame was still there | Check pass depth against the tool library's rules (0.3 mm a pass for chamfers in aluminium). It was split into 5 passes |
| The first version of the pass-splitting script left reversed arcs as clockwise, which would have cut the long way round each corner into the part | Check the output of every hand-written or post-edited file independently, not only the script's own report |
| The design notes gave R13 circles for the D-pad and ABXY recesses. In v11 they are R14.4 arcs joined to the side edges | Read geometry from the model, not from the docs |
| Paper shims were assumed to add 0.09 mm a sheet wherever they were placed. Three sheets not under the clamps gave 0.136; under the clamps they gave 0.271 | Measure what the shim does. It only works directly under the clamps |

The code-level checks (replay, feed verification, path sampling) were reliable. The problems came from assumptions that weren't measured, and most were caught by the user's questions: why level to the top, how the chamfer could be cut before the outline, why start at 80 %, why measure height from the spoilboard.

## Checklist for the next part

**Before posting:**
- [ ] Map the minimum thickness of the model and report anything under about 0.8 mm.
- [ ] Replay every posted file against the STL, in sequence and against the final shape.
- [ ] Check the air share of each operation, not only the cutting load.
- [ ] Check every pass depth against the tool library's per-pass rules, especially cuts that engage both sides.
- [ ] Make cuts that meet on a line overlap, or overrun one into air.
- [ ] Read geometry from the model.

**On the machine:**
- [ ] Test anything new in scrap first, and record the spot.
- [ ] Lubricate aluminium cuts.
- [ ] Use the feed override to adjust live. Don't go so low that the chip thins to rubbing (S2 02 at 70 % would have matched the cut that tripped the spindle alarm).
- [ ] Tick the run checklist and keep the controller log.

**For setups and probing:**
- [ ] Give approach heights in work Z, and look before probing.
- [ ] Level to the machined face, not the raw top. After the flip, the raw top had to read about 0.08 mm lower on the right, because setup 1 faced 0.40 at the left end and 0.48 at the right.
- [ ] Put shims directly under the clamps, and measure the result.
- [ ] Probe dowel holes at two spindle angles and average them. Check the hole spacing (182.27 nominal) and the midpoint against the previous setup.

## Tools and scripts

Fusion Personal posts rapids at the cutting feed and its operations lack some options, so these scripts edit posted files. Re-posting from Fusion loses their changes, so run them again after any re-post. The scripts are not published; the table says what each one did, which is what a raw Fusion post lacks.

| Script | What it does | Used on |
|---|---|---|
| Feed-up script and its verifier | Raises straight moves wholly above Z+0.5 to F1000, and checks that only those feeds changed | S1 05, S1 08, S1 12a, S1 12b, S2 06, S2 08 |
| Drill-peck script | 0.2 mm pecks, full retract and a 1 s pause, the proven Ø1.15 cycle | S1 07 |
| Thread-pass script | Thread passes at equal metal removal (0.122 / 0.152 / 0.175), against Fusion's overshooting 0.123 / 0.173 / 0.223 | S1 08, S1 09 |
| Feed-set script | Changes one cutting feed and checks nothing else changed | Not needed now: the Fusion job has F300 on S2 03 and S2 04 |
| Chamfer-pass script | Splits the C0.5 chamfer into 5 passes, back and forth | S2 09 |
| Height-probing program (S2 00) | Touches the sheet top at both ends, for levelling after the flip. Run it from MDI with `-v` | Setup 2 |

Two programs were written by hand instead of in Fusion: the back-edge foil skim (S1 12a2) and the maker's mark (S1 13).

## Rear v13 (2026-11-11 to 11-14)

The rear shell was machined from a 200 × 100 × 15.47 mm aluminium block on the same machine, in three setups: setup 0 for the pin bores, then setups 1 and 2 on the bed pins, flipped front to back. The setup 1 and 2 operations were built by a script in Fusion, generated one at a time, posted, and replayed with both setups in sequence. The part came off its tabs cleanly [user: "13 finished very cleanly"]. Details: the [run checklist](../cnc/rear/operations-checklist.md).

### What worked

- **Replaying both setups as one job.** The replay script replays setup 2 on the stock setup 1 left. Each time, it caught something before the part did:
  - S2 01b running into uncut stock at part + 5;
  - a release that overlapped setup 1's ring by only 0.05;
  - chamfer chains that came out empty or on the wrong side.

  After every change, the whole job was replayed again from S1 01, in running order.
- **An independent review** by a separate agent with its own simulator. Its findings fixed the release overlap, the clamp zone and the step-end corners before anything was cut.
- **Finishing passes.**
  - Facing at 3.6 stepover left ridges. A last 0.1 at 1.8 stepover gave "a really good finish" [user], and it is now the `face_finish` profile on the Ø6.
  - The maker's mark came out cleaner when its file was run a second time.
- **A saved levelling grid.** It was probed once per setup from MDI (G32), saved with `M374`, and reloaded with `M375` after a reboot. The controller applied it within 1.1 µm of the probed grid.
- **Stopping a long file and resuming it from a line.** S1 04 (the 172-minute cavity adaptive) was stopped overnight and resumed the next day. The resume file came from a script: it lowers the feed where the replay finds heavy cuts, and on tight curves to stay within the machine's configured acceleration. The part didn't move.
- **The feed override as a sensor.** At 130–140 % the Ø6 adaptive cut better than at 100 %.

### What went wrong

| What happened | Rule for next time |
|---|---|
| **Setup 0's through holes failed four ways.** <br>• The 1/8" milling the full 15.47 at F500 chattered. <br>• Milling with two tools still left the pins tight. <br>• A 4 mm HSS drill stalled the spindle at its second peck, three times. <br>The Fusion F on a small helical orbit is the tool centre's feed, so the edge ran 4.4× faster than intended | Scale helical feeds by R_hole / R_orbit. Don't plan on drilling through 15 mm with a 4 mm drill. Mill Ø4.10 from one face and drill a Ø3 through it to probe from the other face. Cut the second pair of bores on the pins, in the frame of the setup that uses them |
| **Fusion crashed five times.** <br>• Four were from touching `isOpen` on a chain selection. <br>• Generating four ops at once killed the calculation process. | Don't touch `isOpen` on a chain selection. Use sketch curves for open chains. Generate one op at a time |
| **The Ø6 adaptive (0.72 radial, F800) rubbed.** The chip is about 0.014 mm after radial thinning. S2 04's walls rubbed while the lower levels were cut, and S1 04 got hot enough to pause for cooling | The tool library's row stays at F800 for now [user, 2026-11-14, F1040 proposed and declined]: use the override (130 %) when the walls rub. Lubricate, and plan cooling breaks on runs over about an hour |
| **Burrs on notch and opening edges.** S2 02 left them, and chamfers A–E were designed in the middle of the job | Plan edge chamfers when building the CAM. Edges that meet the faceplate stay sharp [user]: skim a lip off them (S1 11), don't chamfer |
| **The first chamfers were heavier than the tool's row in the tool library.** B went in 0.25 steps and C in one 0.3 pass, against the 90° chamfer's 0.14 stepdown. Even at ≤0.15 a pass plus a spring pass, the result was only "decent" [user] | Keep chamfer passes ≤ 0.15 with a spring pass. Next, try a slower or shallower finishing pass |
| **The mark at 0.1 deep with the 60° V was too faint** | 0.2 deep with the 30° V, in two passes, plus a spring pass |
| **Two S2 08 files sat on the SD card:** the peck-pause script's output and Fusion's raw `_posted` file | Keep a post-edit script's raw input in a subfolder, so each step has one file that can be run |
| **Ops added through the API go to the end of their setup,** so Fusion's list stopped matching the running order. The replays used the posted files in checklist order, so they were right | Move each new op into place (`moveBefore` / `moveAfter`) and check the order before saving |
| **XY0 after the flip.** <br>• Probing the bores failed its checks, so XY0 came from the Ø3 holes. <br>• The same pair read 0.074 shorter than in setup 1, and the faceplate read 0.06 short. | An X–Y skew of about 0.05° fits both; not confirmed yet. Compare a hole pair against the previous setup, not against nominal (research) |
| **Model-edge chamfer chains closed round the whole face loop,** cutting every notch | Project the edges into a sketch at the face's level, one chain per curve. Revert the chain when the air lies left of the curve's direction (flipped setup) |

### Checklist additions for the next part

- [ ] Rough, then finish: a 0.1 face finish at 1.8 stepover where a faced surface shows, and a spring pass on every V-bit and chamfer trace.
- [ ] Fusion feed optimization on every adaptive and rest op: 80 % at inner turns over 10°, radius ≤ the tool's. Fusion's 25° default barely slows anything.
- [ ] Run the feed-up script and its verifier on every slow file.
- [ ] Plan edge treatment with the CAM: chamfers where burrs will form, and hard edges where the part meets another.
- [ ] Compare each op's settings with the previous part's equivalent op (stepdown, chip, feed).
- [ ] One runnable file per step on the SD card.
- [ ] Put Fusion's list in running order, and replay the whole job after every change.

### Rear scripts

These are not published either.

| Script | What it does |
|---|---|
| Replay script | Replays setups 1 and 2 against the stock and the model (0.05 grid). Setup 2 starts from what setup 1 left |
| Release check | After both setups, checks that only the tabs join the part to the frame |
| Reach checks | Flute and shank reach per file, and how close each tool comes to the clamps |
| Model map and run times | The model's solid columns for the replay, and run time per file |
| Peck-pause script | The Ø1.15 peck cycle with 1 s pauses (the faceplate's drill-peck script dropped modal-Y holes) |
| Slow-arcs script and planner-speed check | Lower F on tight arcs to the configured 150 mm/s², and show the speed the firmware's planner allows |
| Resume script | A resume file from a lift-off line, with the feed lowered where the replay finds heavy cuts |
