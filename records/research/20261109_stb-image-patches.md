# stb_image patches

Date: 2026-11-09
Type: research

Our copy is `source/external/stb_image.h`, v2.30 (nothings/stb). A line on top of the file says it's
patched; every change carries a `3ds_jigsaw patch` comment. Re-apply these when updating stb_image.

## 1. Out of memory on big PNGs said "no SOI" (2026-11-09)

- Symptom (Old 3DS, `stress_rgba16.png` from tools/make_stress_image.py): "Can't decode image: no SOI".
- Cause: `stbi_zlib_decode_malloc_guesssize_headerflag` returned NULL without setting an error when
  its first malloc (the whole inflated image, ~32 MB for a 2048² 16-bit RGBA PNG) failed. The error
  text left over was from `stbi_info`'s JPEG probe ("no SOI" = not a JPEG).
- Fix: that path now sets `stbi__err("outofmem", ...)` before returning NULL.
- Check: host decode under `ulimit -v 40000` gives "outofmem" (unpatched: empty reason).
- Memory measured on host (max RSS): 8-bit PNG / q100 JPEG 2048² ~25 MB, 16-bit RGBA PNG ~66 MB.
