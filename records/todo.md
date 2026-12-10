# 3DS Jigsaw — TODO

Open work only. Completed work is in [reports/](reports/) and listed in
[history.md](history.md). Loose structure is intentional; this is a working snapshot, not a
release schedule.

## Planned / next

### Scratchpad notebook
Design agreed with the user 2026-10-31; not started (was once planned for 1.4).

- L+R+A opens it, from the menu and in game (puzzle paused); same combo/B closes. Not in
  any menu or help line; documented in the README only.
- Canvas = whole bottom screen 320x240, 4 bits/pixel (blank + 8 crayon colors), round brush
  stamped along touch segments, fixed thicknesses, pen/eraser. 80 pages per notebook.
- Tools on buttons: L/R pages, D-pad color/thickness, X pen/eraser (exact map TBD).
- Top screen: overlay (name, page n/80, tool, color, thickness, button help) over the
  picture that was showing (menu thumbnail / puzzle).
- Undo: last 10 strokes (page snapshots, ~38 KB each).
- One file per notebook (notes folder on SD), unlimited notebooks, pages RLE. Pages kept
  RLE-compressed in RAM while open; SAVE ONLY ON CLOSE (SD writes can take seconds), and
  also on HOME exit / power off (apt hook) and when the puzzle is closed (save + exit also
  leaves notebook mode).
- Notebook list (littlemenu): new (auto "Notebook N"), rename (keyboard), delete.

### Desktop port
User asked 2026-10-31 to look into it. `source/` is pure C and host-tested, so cuts, board,
saves and baking should carry over; `source_app/` (citro2d, ndsp, apt, SD, sockets) would
need a desktop layer. Nothing decided: library, platforms, scope.

### Tessellations
- Plain Diamond menu style: not yet (user).
- More pattern pictures: the user drops them in `ignore/` and we check whether a usable
  lattice can be read or drawn. See
  [Gryphon/pattern notes](discussions/20261103_gryphon-and-tessellation-patterns.md).
- No knobs on tessellations (user).

### Ideas
- General contrast option, not tied to overlays (user, 2026-10-27).
- Bigger table. Easy path: `GAME_TABLESCALE` (3.0 = 3x puzzle size each way). Caveats:
  saves store absolute positions, not table size, so old saves would sit in the top-left.
  Fix = table scale in header byte 24 (0 = old = 3x) and shift every group by half the size
  difference on load. Full zoom-out fits the whole table, so pieces get smaller there (4x:
  3/4 size). `GAME_SCATTER` is a fraction of the table, so the scatter spreads too unless it
  is made absolute (undecided). No known perf cost.
- Thumbnail cache. Menu thumbnails are decoded from the full picture every time the options
  open (~1-2 s on Old 3DS, estimate). Plan: per picture, the plain (no overlay) 320x200 RGB
  shrink (~190 KB) as a cache file, checked by the picture's size + mtime like the piece
  cache; picfiles rename/delete/size include it; overlay still applied on top by thumb.
  Rejected alternative: reuse the piece cache's preview (only exists per settings, cropped,
  overlay baked in).
- List + delete music on the upload page, after music upload. Page-side confirm (the server
  only runs while someone is on the upload screen); no puzzle delete there (the app already
  has it, and it would need `picfiles_delete`) (user, 2026-10-28).
- Puzzle list as a table. Favoured: move "[N left]" into a right-aligned column at
  `PMENU_VALUEX` (keep the status circles). Also floated: mini progress bar (fraction from
  groups vs piece count; noisy), time played column, done puzzles sorted to the bottom
  (optional) (user, 2026-11-07, undecided).
- Possibly re-center the info panel (8 px high since the CPU line went; offered, no answer).

## Hardware verification / edge cases

- Whimsy warning on Old 3DS at big counts? Wild 2000 with many whimsies takes over a minute
  on Old 3DS; user said not yet (2026-11-09).
- Cut sample speed on Old 3DS: up to ~8 s with whimsies. Host is 0.7-33 ms per sample, so
  likely not the cut alone (guess: low-priority worker on the main core; at most one stale
  cut finishes first, latest wins). User: fine for 1.3. Later ideas: on-screen timer first,
  then a cancel flag (checked between tries/whimsies/pieces) or fewer preview pieces.
- Upload over Wi-Fi, still unverified: upload from a phone; Wi-Fi off; sleep/HOME during
  the upload screen; several files including a name clash; the per-file name boxes with
  names actually sent; "Send originals instead". The canvas-blocked warning itself works
  (2026-10-27). Details: [Wi-Fi upload plan](reports/20261027_webupload-plan.md).
- Rename picture, still unverified: the "Opening the keyboard..." screen, cancelling the
  keyboard, case-only rename on the SD, and the name-clash message.
- Upload screen: the "(waiting for SD)" hint was kept; long names on the "Receiving X...
  N%" line still run off the right edge (~65 chars fit at 0.5, estimate).
- Optional: speedup on/off on the upload screen timed from the user's host; kept on
  meanwhile.
- Windows resize script (`resize_images.bat` / `.ps1`) has never been run (no PowerShell in
  the container).
- New 3DS C-stick full tilt; `GAME_CSTICK_RANGE` 146 is a guess (values past it clamp).
- Circle Pad Pro on Old 3DS: unsupported (would need a `hidShouldUseIrrst` override;
  unknown).
- Occasional click at music track changes: cause unknown (track end vs queue clear).
- `ndspChnWaveBufClear` leaving our wave structs safe to reuse right away (we mark them
  FREE); not re-checked upstream.
- `savewriter`'s libctru thread / LightLock / LightEvent calls were written from memory and
  never checked against upstream (autosave seems to work in use).
- Watch user feedback (GBAtemp / GitHub issues): New 3DS speedup, high-piece-count frame
  rate.
- The 1.5 hardware checklist has unchecked items. The most useful remaining checks are
  the Max warning paths, High colors/dither on device, 2000 pieces at Max (12 pages), the
  built-in painting update scenarios, and tray edge cases. Full list:
  [1.5 report § Hardware test checklist](reports/20261109_release-1.5.md#hardware-test-checklist-at-release).

## Shelved

### Wood cuts
Shelved 2026-10-30. Code lives in `source/wood/` (woodcut, strokecut, snakecut, pottscut,
mazecut; host only, the 3DS Makefile does not build it) and is out of `cutter_init`.
Tests: `./build_host/tests wood`. Resume point and all findings:
[Wood cuts research](research/20261030_wood-cuts.md).

- User idea for later: build a wood cut on top of the new maze generator (`mazepiece`).
- Keep the maze look the user marked important: `ignore/maze/spiral/curl0.85_flip0.25.png`
  = `MAZECUT_STYLE_CURLY` (hex, corridor 0.28, straight 0.1, blur 0.12, curl 0.85,
  flip 0.25). Also liked: `maze/curl/f_curl_potts_strong`.

## Constraints / notes to preserve

- Keep the unused maze cap code in `mazepiece.c` (user: may use it for other modes).
- No knobs on tessellations (user).
- Random Rect stays at 50% four-cornered pieces (user: felt perfect; ratio sweep was only
  to look).
- Puzzle saves: never break old saves when cheap; pinned cut hashes protect in-progress
  puzzles.
- The project source should not point into `ignore/`; comments that did were removed.
