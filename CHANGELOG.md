# Changelog

All notable changes to kicad-pcb-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## [0.1.0] — 2026-11-23

### Added

- `kpcbread`, `read` and `read_with`: a board file read into the outline with its cut-outs, the mounting holes and every footprint with its courtyard box, 3D model, height, kind and board edge. Faults carry the file, the line and the column.
- `kpcboutline`: Edge.Cuts lines, arcs, circles, rectangles, polygons and Bezier curves joined into rings, classified into an outline and cut-outs, with a panel and an island refused.
- `kpcbgeom`: KiCad's rotation sense, areas, distances, and arcs, circles and curves flattened to a tolerance.
- `kpcbheights`: a table of nominal package heights measured from the KiCad 10 library models, and `mesh_height` for a height measured from an STL.
- `kpcbboard` and `kpcberr`: the facts and the faults.
- The forms of KiCad 5 to 9 and the files of KiCad 10: `footprint` and `module`, `property` and `fp_text`, three-point and centre-and-angle arcs, `offset` and `at` for a model.

### Known

- `sexpr-nv` and `stl-nv` are sibling paths in `novo.toml` until they are published; `novo pkg publish` refuses a path.
- A height from the table is nominal. A `Height` field wins.
