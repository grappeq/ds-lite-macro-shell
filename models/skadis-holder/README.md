# Skådis holder

A 3D-printed tray that shows the finished console on an IKEA Skådis pegboard. It holds the console upright by its bottom edge and corners, so the screen and buttons stay in view. The console lifts straight out.

![The console in the holder on a Skådis board (rendering)](../../docs/images/readme/skadis-holder.jpg)

It has been printed and used with the finished console. Faceplates v11 and v12 have the same outline, so it fits both.

All sizes are in mm.

## Files

| File | What it is for |
|---|---|
| `skadis-holder.stl` | Printing. It already stands the right way up |
| `skadis-holder.step` | Changing it in any CAD program |
| `skadis-holder.f3d` | Changing it in Fusion, with named parameters |

## Printing

Print it standing up, the way it hangs, with supports on. The only real supports are two thin posts under the hooks. It takes about 25 g of PLA (0.2 layers, 3 walls, 20 % infill).

## Hanging it

The two hooks go into slots 80 apart in the same row. Push them in and let the holder drop about 6. The two pegs sit in the slots one row below and stop it swinging.

The hooks need about 4 free behind the board.

## Sizes

| | |
|---|---|
| Holder | 140 wide, 49.5 high, stands 21.3 out from the board |
| Clearance round the console | 0.5 at each side, 0.8 front to back |
| Openings underneath | Volume slider, cartridge slot, headphone jack (plug up to Ø10) |
| Skådis board | Slots 5 × 15, 40 apart in a row, board 5 thick |

## Parameters to change

In Fusion, open Change Parameters:

| Parameter | Now | What it does |
|---|---|---|
| `board_t` | 5 | Thickness of the board |
| `gap` | 0.5 | Clearance at each side of the console |
| `play` | 0.8 | Clearance front to back |
| `lip` | 2.5 | Height of the rim in front of the console |
| `side_front`, `side_back` | 18, 26 | Height of the sides, at the front and at the board |
