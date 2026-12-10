# Flower tessellation

Date: 2026-11-01
Type: discussion — shelved

Idea: one whole flower per piece, in the same spirit as the Lizard tessellation. The
whole-flower outline is a hexagon with the same point-symmetric S on every edge (all tiles
alike: six petals, pinwheel effect). Geometrically it is a special case of the existing
hexagon lattice, so it needed no new cut code — just a new `TessShape`.

The "stubby" curve was the user's favourite. A 75% and a 60% petal-length variant were
also tried. Distinctness at variation 0.08 was measured: p10 about 1.8 px at 500 pieces
and 4.0 px at 100.

Outcome: shelved by the user because it was too similar to the Lizard. The shape remains in
`tesscut` as `TESSCUT_SHAPE_FLOWER`, but it is not in the menu and is not wired into the
game. Previews were kept in the old `ignore/flower/` output folder.
