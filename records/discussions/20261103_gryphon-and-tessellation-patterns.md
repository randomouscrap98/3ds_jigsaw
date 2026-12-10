# Gryphon photo and other tessellation pattern ideas

Date: 2026-11-03
Type: discussion — skipped ideas / notes

## Gryphon

A gryphon photo was considered as the source for a translation-only tessellation. The
tiles were small (roughly 25-30 px) and the photo was angled, so the plan was to fit the
lattice and average all tiles rather than trace one.

Outcome: skipped. The image may be Escher's Pegasus (No. 105?) and is still under
copyright. No code was built for it.

## Other pattern notes

- A plain Diamond menu style was requested but not built yet; this stays open in
  [todo](../todo.md).
- For Trihook, bow, wave and corner-move variants were tried. They remain available in
  `TessVary` if wanted later, but the shipped Trihook uses slide-only variation.
- More tessellation patterns are welcome. The workflow was: the user drops a picture into
  the `ignore/` scratch area, and we check whether a usable lattice can be read or drawn
  from it.
