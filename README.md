# Aluminium Game Boy Macro shell for the DS Lite

A **Game Boy Macro** is a Nintendo DS Lite with the top screen taken off, so it becomes a one-screen handheld, mostly used for Game Boy Advance games. This repo has everything to make a new shell for one: 3D models you can print, and the files to machine the same parts from aluminium on a desktop CNC.

| Front | Back |
|---|---|
| ![The finished console from the front: an aluminium faceplate with a dotted grip pattern, a brass frame round the screen, and the original D-pad and buttons](docs/images/readme/console-front.jpg) | ![The finished console from behind: the aluminium rear shell with speaker holes, the battery cover, a dot pattern below an angled step, and the brass sliders in the edge](docs/images/readme/console-back.jpg) |

The finished console: faceplate v11 (dotted front), rear shell, battery cover, brass sliders, and the acrylic lens in its brass frame. The "KG" engraving on the back is my maker's mark; the published rear model does not have it.

The same parts as drawn:

| Front | Back |
|---|---|
| ![The faceplate: screen window, D-pad and button openings, and a dotted grip pattern](docs/images/readme/faceplate-front.png) | ![The rear shell from behind: speaker holes, battery cover, and a dot pattern below an angled step](docs/images/readme/rear-back.png) |

## What you get

| Part | What it is |
|---|---|
| **Faceplate** | The front, with the screen window and button openings. Comes with a dotted grip pattern or a plain front. |
| **Rear shell** | The back half that holds the board, battery and cartridge slots. |
| **Battery cover** | Screws onto the rear shell. |
| **Volume and power sliders** | Small parts that replace the stock plastic sliders. |
| **Screen lens** | A clear cover for the screen, cut from acrylic. |
| **Skådis holder** | Optional. A 3D-printed tray that shows the console on an IKEA Skådis pegboard. |

You also need a DS Lite to take the insides from, 12 small screws and 2 pins. The list is in the [build guide](docs/build-guide.md).

## Can I make this?

**With a 3D printer:** yes. Print the STL files in `models/`. Each design was test-printed and fitted to a real DS Lite before any metal was cut, though not always in its latest version (the table below says which). Printing is also the right first step if you plan to machine it. One catch: the screw holes are sized to be tapped in metal, so they are too small for self-tapping screws in plastic. Resize them before you print; the [build guide](docs/build-guide.md#printing-the-parts-first) lists which.

**With a CNC machine:** yes, if it can cut aluminium with small tools. The parts are designed for a 1/8" (3.175 mm) end mill, with a 1 mm end mill for fine detail and M1.4 threads. They were cut on a Makera Carvera Air. You get the STEP files, the Fusion CAM projects, and notes on what went well and badly.

**With neither:** a print service can make the STL files, and a machining service can quote from the STEP files.

## Which files to use

Everything is in [`models/`](models/). STL is for printing, STEP is for CAD and CAM.

| Part | File | Has it been made? |
|---|---|---|
| Faceplate v11 | `ds-lite-macro-faceplate-v11` (dotted front), `-v11-plain` (plain front) | **Printed and machined.** This is the proven one |
| Faceplate v12 | `ds-lite-macro-faceplate-v12` (dotted front), `-v12-plain` (plain front) | **Printed**, not machined. It is v11 with a thicker ledge under the lens (0.65 mm instead of 0.30), and nothing else changed |
| Rear shell | `ds-lite-macro-rear-v13-nomark` | **Printed** (as v12, nearly the same) **and machined** |
| Battery cover | `ds-lite-macro-battery-cover-v12` | **Machined** |
| Sliders | `sliders/volume-slider`, `sliders/power-slider` | **Printed, they fit, and machined** from brass |
| Lens | `lens/` | **Machined** from 2 mm acrylic. Fits faceplate v11 and v12 |
| Skådis holder | [`skadis-holder/`](models/skadis-holder/README.md) | **Printed**, and it works. For 3D printing only |

For printing, use a plain-front faceplate: the dots are meant for a cutter.

The machined parts (faceplate v11, rear, battery cover, sliders and lens) have been assembled round a DS Lite, and the console works.

## Two things to know before you start

**In a metal shell, the whole case is connected to the battery's minus side.** The board touches the shell through the cartridge slots and the shoulder buttons. If anything on the battery's plus side touches the case, it shorts. On this build a fuse blew after a screen swap, and the likely cause was the new screen's bare metal back touching the board. Cover the back of the screen with insulating tape before you close the case. The [build guide](docs/build-guide.md#before-you-close-the-case) says where.

**There is no ready-to-run G-code.** The files I ran were made for one machine, its tools and its clamping, so they would not be safe on yours. Make your own toolpaths, starting from the CAM projects in `cnc/`.

## Where to read more

| If you want to | Read |
|---|---|
| Build one | [Build guide](docs/build-guide.md): what to buy, printing, machining, assembly |
| Machine the parts | [CNC files](cnc/README.md): each part's CAM project and its order of operations |
| Avoid my mistakes | [Machining lessons](docs/cnc-lessons.md) |
| Change the design | [Design reference](docs/design.md): every dimension and where it came from |

The design reference is my working notes, published as they are. It is detailed and uses shorthand; the build guide is the easier way in.

## What's in each folder

| Folder | Contents |
|---|---|
| `models/` | The parts as STEP and STL. `reference/` has the original faceplate this one is based on. |
| `docs/` | The build guide, the design reference and the machining lessons. |
| `cnc/` | For each part: the CAM project and the order of operations. |

## What is not here

- **Scans of the original shell.** The rear was designed from measurements of [Wesk's DS Lite scans](https://bitbuilt.net/forums/posts/65514/). They are his, so get them from his post.
- **The DS Lite board layout** used to place parts. It comes from the BitBuilt thread "Board scan DS fat / DS lite / DSi pcb scan and schematic".
- **G-code.** See above: post your own from the CAM projects.
- **The design history.** The working repo has a long log, check pictures, earlier revisions and helper scripts. Only the current files and the notes a builder needs are published.

The notes still mention some of these files by name.

## Credits

This shell stands on two people's work:

- **Georgio Mosqueda (gb9k)** designed the [GameboyMacro faceplate](https://github.com/gb9k/GameboyMacro) and released it under the MIT licence. The faceplate here is his 4-button faceplate, changed to fit this rear shell and restyled. His original files are in `models/reference/faceplate-gb9k/`.
- **Wesk** scanned all five original DS Lite shell parts and [shared the scans on BitBuilt](https://bitbuilt.net/forums/posts/65514/). The rear shell, battery cover and sliders were designed from measurements of those scans.

The parts were designed, and the toolpaths built, with Claude (Anthropic) driving [ScanRuler](https://www.npmjs.com/package/scanruler-mcp), FreeCAD and Fusion. The designs were checked by printing and fitting them.

## Licence

- **Models, CAM projects, documents and pictures:** [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). You can make, change and share them for non-commercial use, if you give credit and share under the same licence.
- **The faceplate** is based on the gb9k GameboyMacro faceplate, © 2020 Georgio Mosqueda, MIT licence. His notice is in [LICENSE.md](LICENSE.md) and has to stay with any copy.

Details are in [LICENSE.md](LICENSE.md).

This project is not affiliated with or endorsed by Nintendo or IKEA. "Game Boy" and "Nintendo DS" are Nintendo's trademarks and "Skådis" is IKEA's, used here only to say what the parts fit.
