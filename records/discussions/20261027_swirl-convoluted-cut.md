# Swirl / "convoluted" cut

Date: 2026-10-27
Type: discussion — shelved

The user described cuts that are mostly rectangular but with a "convolution" warping a patch
of the puzzle, some pieces having three tabs.

Two approaches were discussed:
1. Warp the grid geometry with a smooth field. Topology stays unchanged, so board, snapping
   and saves need no rewrite. It needs per-piece tile offsets and a warped-quad hit test
   that keeps the forgiving "cell, not exact shape" feel.
2. Real T-junctions / variable neighbour counts. This needs a general piece graph and a
   rewrite of board, saves and layout.

A prototype of option 1 was built: a twist map `ang * (1 - d/R)^2`, bisecant per swirl, with
tabless S-wave edges near swirls. It produced no self-crossings. Pieces moved up to about
0.55 cell in the gentle case and about 1.35 cells in the strong case; strong swirls made
long thin slivers that would need a minimum-width check.

Outcome: the user said it was not what they meant, so the work was shelved. The prototype
and previews were kept in the old irregular-research tool folder. The general cut graph
landed later for other reasons, but the swirl warp itself was not wired into the game.
