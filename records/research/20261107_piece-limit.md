# Piece limit (1000 / 2000)

Date: 2026-11-07
Type: research

Feasibility of going past 500 pieces (2026-11-07). Measured on the host with a scratch
program (cutter_init + layout_fit + cutter_geo, 1024x768 picture, seed 1234, PGFX_MAXPAGES 3,
PGFX_MAXSIDE 1024). Old 3DS numbers are guesses (assumed ~30-50x slower than one host core).

## Measured (host)

| Style | 500 pcs | 1000 pcs | 2000 pcs | pages at 2000 |
|---|---|---|---|---|
| Classic / Irregular / Wild | 13-23 ms | 26-40 ms | 72-76 ms | 2 |
| Random Rect | 48 ms | 151 ms | 599 ms | 2 |
| Random | 153 ms | 614 ms | 2913 ms (superlinear) | 2 |
| Hex | 0 ms | - | 1 ms | 2 |
| Pinwheel | 17 ms | - | 78 ms | 3 |
| Lizard / Trihook | ~100 ms | - | ~410 ms | 3 |
| Maze | 8 ms | - | cut fails | - |

Cell (piece) size: 39 px at 500, 28 px at 1000, 19 px at 2000 (52x39 grid). cutter_geo is
under 5 ms everywhere.

## Findings

- Texture memory is not the limit: the picture is capped at 1024 px long side, so total
  tile area barely grows with count; 2000 still fits in 2-3 pages (4 MB each).
- Picture resolution is the limit: 2000 pieces = 19 px pieces, ~5 px tabs; play needs zoom
  and zoom blurs. A 2048 px picture would need ~4x the texture memory (~32 MB, guess): out for
  Old 3DS, maybe New 3DS (extended memory, unverified). 2-byte formats halve it but hurt the
  antialiased edges.
- Old 3DS cut time (guess): grid styles 2-4 s (fine); Random ~1.5-2.5 min (needs its
  superlinear step fixed first); Random Rect / tess styles ~15-30 s.
- Rendering: off-screen pieces are culled (render.c), but fully zoomed out it is ~2000
  sprites per frame (Old 3DS maybe 4-10 ms, guess). C2D_Init(C2D_DEFAULT_MAX_OBJECTS = 4096):
  the selection glow (one extra sprite per selected piece) could push past it; cap it.
- Not measured: whimsies at 2000, cache bake time, board ops (drop/merge, drawlist) at
  scale, table size and scatter at 2000.

## Recommendation (user agreed)

Add 1000 for every style except Maze, and 2000 for the grid styles (Classic, Irregular, Wild)
and Hex. Keep the 1024 px cap; try the small pieces on hardware before thinking about bigger
pictures (New 3DS only). Plan item: [plan](../todo.md).

## Measured later (2026-11-07)

- Host cut at ~2000 pieces (52x39): whimsies roughly double the time per level on grid styles
  (Irregular/Wild whimsy 2 = 1.94 s, the worst at 2000). Full table in [history](../history.md).
- New 3DS hardware: fast generation, ~20 fps fully zoomed out, 19 px pieces too small. Next steps
  in the [plan](../todo.md) (RGB5A1, speedup, cut progress).
