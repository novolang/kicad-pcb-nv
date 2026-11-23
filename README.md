# kicad-pcb-nv

A KiCad board file (`.kicad_pcb`) holds a board's outline, its holes and its footprints among tracks, zones and text. A housing needs only the first three: where the board ends, where a screw can pass, and which part stands where and how tall it is. This package reads those facts from the bytes of a board file, and every refusal names the file, the line and the column.

## What it reads

| Fact | Where it comes from |
| --- | --- |
| Outline | The Edge.Cuts layer: lines, arcs, circles, rectangles, polygons and Bezier curves, joined end to end into closed rings and flattened to a stated tolerance. The largest ring is the outline. Every ring inside it is a cut-out. A graphic inside a footprint counts too. |
| Mounting holes | Non-plated pads, a plated pad in a footprint whose name holds `hole`, and a circle of no more than 6 mm on Edge.Cuts. Each hole has its position, its drill, the diameter of its pad and the footprint it belongs to. |
| Footprints | The reference, the value, the library name, the position, the rotation and the side. The courtyard as a box in board coordinates, taken from the footprint's courtyard graphics, from its pads when it has none, or from its origin. |
| 3D model | The file of the first model, with its offset, scale and rotation. |
| Height | The `Height` field when the footprint has one, else a row of a table of package heights chosen by the footprint name and then by the model's file name. The row is recorded as the source. |
| Kind | `connector`, `led`, `button`, `module`, `hole` or `other`: the `Opening` field when the footprint has one, otherwise a guess from the reference and the library name. |
| Edge | The side of the board a part's courtyard crosses or touches, `left`, `right`, `top` or `bottom` by the outward normal of that outline segment, with the segment's index and the gap. |

The forms of KiCad 5 to 9 are read, and the files KiCad 10 writes. A footprint is a `footprint` or a `module`. Its reference and value are `property` forms, or `fp_text` forms in the files of KiCad 6 and earlier. An arc is three points, or in the files before KiCad 7 a centre, a start and an angle. The offset of a model is `offset`, or `at` before KiCad 7. A header version outside 20171130 to 20260630 is refused by its number.

## Install

```
novo pkg add kicad-pcb-nv
```

The package depends on [sexpr-nv](https://novo-lang.org/packages/sexpr-nv) and on [stl-nv](https://novo-lang.org/packages/stl-nv). Neither is published yet, so `novo.toml` names both by a sibling path, and the lines become registry ranges when they are.

## Example

```novo
use std.env
use std.fs
use kpcbboard
use kpcbread
use kpcberr

fn main() [io, fs]
    let args = env.args()
    match fs.read_bytes(args[1])
        None => println("cannot read ${args[1]}")
        Some(src) =>
            match kpcbread.read(src, args[1])
                Err(e) => println(e.message())
                Ok(b)  =>
                    println("outline of ${list.len(b.outline)} corners, ${b.area} mm2, ${list.len(b.cutouts)} cut-out(s)")
                    for h in kpcbboard.mount_holes(b, 2.0)
                        println("hole at ${h.x}, ${h.y}: drill ${h.drill}")
                    for p in kpcbboard.connectors(b)
                        println("${p.ref} faces ${p.edge}, ${p.height} mm (${p.height_source})")
```

On the board `tests/fixtures/usbc_board.kicad_pcb` the program prints a 4-corner outline of 600 mm2 with no cut-out, two holes of 3.2 mm, and `J1 faces left, 3.3 mm (table:usb_c)`.

## What the package contains

| Module | Contents |
| --- | --- |
| `kpcbread` | `read` and `read_with` turn bytes into a `Board`; `ReadOptions` and `options` hold the tolerances. |
| `kpcbboard` | `Board`, `Footprint` and `Hole`, and the questions asked of them: `connectors`, `of_kind`, `on_side`, `mount_holes`, `part`, `tallest`, `field`. |
| `kpcboutline` | Joining Edge.Cuts primitives into rings and sorting the rings into an outline and cut-outs. |
| `kpcbgeom` | Points and boxes, KiCad's rotation, areas, distances, and the flattening of arcs, circles and Bezier curves. |
| `kpcbheights` | The height table, and `mesh_height`, which measures a part from the STL that `kicad-cli` exports. |
| `kpcberr` | `KpcbFault`, with a message, a code and a position. |

## The rules a user needs

1. The frame is the file's: millimetres, x to the right, y downward, seen from the front side. A side is `F` for the front and `B` for the back. A part on the back keeps the coordinates the file gives it, and its courtyard is read from `B.CrtYd`.
2. A footprint at angle `a` turns counter-clockwise as seen on the screen: a local point moves to `x' = lx cos a + ly sin a`, `y' = -lx sin a + ly cos a`. A quarter turn is exact.
3. The outline has a positive `kpcbgeom.signed_area` and each cut-out a negative one, whichever way the file drew them.
4. Two endpoints within `join_tol` (0.01 mm) are one point. An outline with a gap is refused with the position of the last primitive that reached it and the coordinates where it stops.
5. A board that holds no Edge.Cuts drawing, a second outline outside the first (a panel), and an outline inside a cut-out (an island) are refused. A second outline inside the first is a cut-out.
6. An arc, a circle and a curve are flattened so that no chord lies more than `arc_tol` (0.01 mm) from the true curve. A circle has at least eight corners and is inscribed.
7. A part counts as at an edge when the distance from its courtyard to an outline segment is at most `edge_tol` (0.5 mm). The nearest segment names the side.
8. A pad hole is read as its smaller diameter when it is oval, and its offset is ignored. `mount_holes` takes a minimum drill and answers only the holes that are a hole of their own: a circle on Edge.Cuts, a hole of a footprint whose name holds `hole`, or the only pad of its footprint. A locating peg of a connector or a jumper is a non-plated hole of a footprint that is something else, and it carries no screw.
9. `height` is zero and `height_source` is `none` for a part that has no field and matches no table row. That is an unknown height, not a flat part.
10. The `Height` field is read in millimetres, with or without a trailing `mm`. A field that is not a number is ignored, and the table answers.

## The heights are nominal

A board file holds no component height, and the table in `kpcbheights` is a guess made by package. Each row is the height above the board surface of the 3D model that the KiCad 10 library ships for a representative footprint of that package, measured from the STL that `kicad-cli pcb export stl --no-board-body --component-filter` writes and rounded to 0.05 mm. A part of the same package from another maker can differ by a few tenths of a millimetre, and a part with a taller body or a latch by millimetres. Where a clearance matters, write the datasheet height into the footprint's `Height` field. `mesh_height` measures a height from such an STL when the 3D library is at hand.

## What is not verified

- The footprint rotation and the placement of the back side were checked against KiCad 10 on boards written for this package, with its design rule check as the oracle. The same checks have not been run on KiCad 5, 6 or 7 files; those forms are read from the file-format description and from public boards, and what they hold has not been compared with KiCad's own result.
- The outline area was compared with the area of the board body KiCad 10 exports as a mesh, on the fixtures. On the public boards the reader's area exceeds the mesh's by no more than the area of the drills in the file, which is what a drilled body predicts. It was not compared hole by hole.
- A Bezier curve on Edge.Cuts is read from its four control points. KiCad 10 loads the fixture that has one, and the curve is not compared with KiCad's own flattening.
- The `Opening` field's values are `connector`, `led`, `button`, `module` and `none`. A designer who writes anything else gets the guess from the reference and the library name.

## Tests

```bash
novo test tests/kpcb_geom_tests.nv      # rotation, areas, distances, arcs, circles, curves
novo test tests/kpcb_outline_tests.nv   # joining and classifying rings
novo test tests/kpcb_read_tests.nv      # the fixtures: outline, holes, parts, edges, refusals
novo test tests/kpcb_edge_tests.nv      # every refusal with its position, fields, kinds, heights, meshes
novo test tests/kpcb_kicad_tests.nv     # the fixtures and the heights against kicad-cli, skipped without it
bash tests/coverage.sh                  # line coverage over src/, merged across the suites
```

`tests/fixtures` holds fourteen boards written for this package in the forms of KiCad 5 to 9. All fourteen load in KiCad 10, which the last suite checks with its design rule check. The suite runs `kicad-cli` from the Flatpak `org.kicad.KiCad` and says so when it skips.

## Licence

Apache-2.0. See `LICENSE`.
