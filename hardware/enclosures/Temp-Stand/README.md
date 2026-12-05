# HoT Info Orbs — Temporary Stand (board rev 2.5)

![The two stand legs](temp-stand-legs.png)

Two printed L-shaped legs that hold the bare rev 2.5 board upright on a
desk, one screwed to each end. It is the quick way to stand the board up
before (or instead of) printing a full enclosure: two small parts, no
supports, about 8 g of filament each.

## Print

| File | What it is |
|---|---|
| `temp-stand-leg-left.3mf` / `.stl` | left leg (as seen from the front, displays toward you) |
| `temp-stand-leg-right.3mf` / `.stl` | right leg |
| `temp-stand-legs.png` | picture of the two legs |

- Print **one left and one right**. The legs are mirror images: two copies
  of one file would put one leg's holes on the wrong side.
- Lay each flat on its base. PLA or PETG, default settings, **no supports**
  (the 10° lean of the upright is well inside what prints without them).
- The `.3mf` and `.stl` files are the same parts in mm; use whichever your
  slicer prefers.

## Fit

- The board's bottom edge rests on the step at the top of the riser, and
  its back face lies against the upright tab. The leg's outer face is flush
  with the end of the board.
- Two **M3 × 8 mm screws** per leg go through the board's two end mounting
  holes into the tab. The tab holes are Ø2.6 mm, so the screws cut their own
  thread in the plastic; the step carries the board and the screws only
  clamp it.
- The board sits 20 mm above the table so a right-angle USB-C plug fits
  underneath, and leans back 10°.

## Dimensions

| | |
|---|---|
| Leg | 60 × 12 × 72 mm: 4 mm base, riser 2 mm thicker than the tab, 4 mm tab leaning back 10° |
| Base | 40 mm ahead of the board face, 20 mm behind |
| Seat | board bottom edge 20 mm above the table |
| Holes | two Ø2.6 mm through the tab, 5 mm in from the board end, 5 mm and 47.78 mm up the face from the step (42.78 mm apart, matching the rev 2.5 board's end holes) |
| Relief | a pocket in the tab starting 9 mm in from the outer face, 8 mm high, so the end display's socket solder tails don't touch the leg |

Fusion source: **HOT Projects / info-orbs-rev2.5-temp-stand** (v2). Its
user parameters (`BaseT`, `TabT`, `TabH`, `Toe`, `Heel`, `FootW`, `Lean`,
`SeatH`, `StepD`, `HoleD`, `HoleIn`, `HoleUp1`, `HoleUp2`, `ReliefIn`,
`ReliefH`) hold the numbers above. The earlier stand for the v1.1
SuperMini board is in [`hardware/v0-demo-stand/`](../../v0-demo-stand/);
it does not fit the rev 2.5 board.
