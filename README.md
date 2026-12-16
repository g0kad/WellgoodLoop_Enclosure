# WellGood Loop Enclosure

3D-printed outdoor enclosure for the [WellGood Loop](https://www.george-smart.co.uk/projects/wellgood-loop/) amplifier board (M1GEO / G8OCV), designed in FreeCAD.

- ASA body with extended back plate and slots for two 25 mm (M6) U-bolts, one above and one below the box
- Loop connects to two single-hole SO239 sockets, one on each side (16.3 mm holes, wall thinned to 3 mm)
- Feeder enters through an M16 cable gland at the bottom, with a flying lead and BNC plug inside the box
- ASA lid with gasket groove, sealed by a TPU-printed gasket; six M3 lid screws outside the seal
- 2.5 mm drain hole in the bottom wall

## Files

| File | What it is |
|---|---|
| `WellGoodLoopBox.FCStd` | FreeCAD model, including a `Params` spreadsheet and reference parts (PCB, BNC, SO239, gland) |
| `build_wgl_box.FCMacro` | Parametric build macro: rebuilds Body, Lid and Gasket from `Params` and re-exports the STLs |
| `stl/WGL_Box_Body_ASA.stl` | Body, in print orientation (back plate on the bed) |
| `stl/WGL_Box_Lid_ASA.stl` | Lid, flipped for printing |
| `stl/WGL_Box_Gasket_TPU.stl` | Gasket, print in TPU |

## Status

Board dimensions are **estimates scaled from photos** of the V3.0 board. Check these against the real board before the final print:

- `pcb_d` – PCB diameter (est. 56 mm)
- `lp_spacing` – LP1–LP2 M3 hole centres (est. 48.5 mm)
- `bnc_tip` – board centre to tip of the BNC socket (est. 51 mm)

## Rebuilding

1. Open `WellGoodLoopBox.FCStd` in FreeCAD (tested on 1.1).
2. Edit values in the `Params` spreadsheet.
3. Run `build_wgl_box.FCMacro` (Macro > Macros…). It rebuilds the parts, saves the document and writes the STLs into `stl/`.

Overall size is about 91.5 × 202 × 38 mm with the U-bolt tabs; internal cavity 68 × 117 × 32 mm.
