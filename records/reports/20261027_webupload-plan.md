# Wi-Fi upload page design plan

Date: 2026-10-27
Type: completed design plan / report

Status: built 2026-10-27 (host-tested; not yet on hardware). User decisions: first list
item, port 80, always re-encode JPEG, "name (2).jpg" on clashes, QR code on the screen,
vendor picohttpparser (not Mongoose: GPL/commercial and huge; user offered to go GPLv2 but
pico + our ~250-line loop was judged smaller to trust) and nayuki's QR library.

Built: source/external/picohttpparser + qrcodegen (provenance lines), storage_cleanname /
storage_freename, source_app/webup (server; test_webup runs it over localhost: page, 404,
two 300 KB uploads with a name clash, non-image refused + cleaned up, 411/413/garbage,
stalled client dropped after the timeout with its .tmp removed, still serving after),
source_app/upload (screen), romfs/upload.html (page; JS syntax-checked with node; real
page served + curl upload smoke-tested on the host), menu item + main MODE_UPLOAD + APT
pause/resume, README section + credits. Unverified (guesses): gethostid() is 0 without
Wi-Fi; sockets need a full restart after sleep; bottom-screen help line layout.
Hardware 2026-10-27: htons needed <arpa/inet.h> (fixed); Firefox "connection reset" =
3DS resets on close right after send (fixed with a lingering close, verified with curl:
page 3958 bytes identical, 404, non-image -> 400, too big -> 413). Real uploads pending.

## What the user asked
An item on the main menu that starts a basic web server; the user opens the shown address
in a browser, picks images, the page resizes them before sending, and they appear in the
puzzle list. Use 3ds_junkdraw's server as a starting point unless it's bad.

## Research: 3ds_junkdraw's server
`ignore/3ds_junkdraw/source/deprecated/webserver.{c,h}` (380 lines; moved to deprecated/,
callers gone from main; usage visible in junkdraw git 12cb861 "Initial romfs serving") and
`romfs/uploadreference.html` (the page).

How it works: socInit with a 1 MB memalign'd buffer, one listening socket on port 80 at
gethostid(), listen socket non-blocking and polled from the main loop (accept), the client
socket switched to *blocking*, the whole request read into a 1 MB buffer, headers parsed
with strstr/strnstr, Content-Length read, response sent with send(). The page resized in
the browser (canvas, rotated for junkdraw's portrait layout) and POSTed raw RGB565 to the
same URL.

Good ideas to keep: polling a non-blocking listen socket from the main loop (no thread),
serving the page from romfs, resizing in the browser with a canvas, POST to the same server.

Problems (why I'd write a new small module instead of copying it):
1. A client that stops mid-request hangs the whole app: blocking recv, no timeout.
2. Whole request in a fixed 1 MB buffer: large uploads fail; we'd rather stream to a file.
3. strstr over the whole buffer after every recv (quadratic; its own comment says so), and
   strstr on binary bodies relies on a NUL terminator.
4. send() not looped: partial sends would truncate responses.
5. No Content-Length / Connection: close on responses; webserver_end frees recv_buf without
   clearing it (double free if called twice); errors carry stray "\n".

## Design

### Menu
- New first item in the puzzle list: "Add pictures over Wi-Fi". Opens an upload screen.
- Upload screen: shows `http://<3DS address>/` big, status lines (waiting / receiving
  name (KB) / saved name / error), and "B: done". Leaving rebuilds the puzzle list so new
  pictures show up (puzzlemenu_refresh).
- No Wi-Fi (gethostid gives 0, or socInit/bind fails): the screen says so plainly.
- HOME/sleep/lid: the server stops (sockets don't survive sleep); the screen says to reopen.

### Server (new, small)
- Pure, host-tested request parsing in `source/httpreq.{c,h}`: request line, headers (case
  insensitive), Content-Length, query parameter, URL decoding, filename sanitizing
  (no path parts, safe characters, length limit, forced .jpg), unique name
  ("name (2).jpg") given the folder listing.
- Sockets in `source_app/webserve.{c,h}`: BSD sockets (portable: the same file runs on the
  host for testing with curl; only socInit/socExit are 3DS-only behind a small #ifdef).
  Listen and client sockets non-blocking; one client at a time; serviced a few times per
  frame from the menu loop with a per-frame byte budget; idle timeout (~15 s) drops a stuck
  client; headers limited to ~8 KB; body streamed to `<name>.jpg.tmp` in 16 KB chunks, then
  storage_commit (rename). Max body ~8 MB. Responses always carry Content-Length and
  Connection: close; send() looped.
- Routes: `GET /` -> `romfs:/upload.html`; `POST /upload?name=<file name>` with a JPEG body
  -> saved into /3ds/jigsaw/puzzles; anything else 404.
- After saving, check the file really is an image (stb_image info, size limits as imageload)
  and delete it with a 400 if not.

### Page (`romfs/upload.html`, tiny, no libraries)
- File picker (multiple, image/*), "Send to 3DS" button, status line per file.
- For each file: decode in the browser, scale so the long side is at most 1024 (same as the
  resize scripts), draw with high-quality smoothing on a white background (flattens
  transparency), canvas.toBlob('image/jpeg', 0.92), POST it with the original name.
- Reuse junkdraw's simple styling. Phones: iOS converts HEIC to JPEG when picking for a
  web page, so photos work.

### Tests
- Host: httpreq parsing/decoding/sanitizing/unique names; webserve end to end on the host
  with curl (GET page, POST image, stuck client times out, oversized body rejected,
  garbage body rejected).
- Hardware: upload from a PC browser and a phone; several files in a row; Wi-Fi off;
  sleep during upload.

## Open decisions (for the user)
1. Menu placement: first item in the puzzle list (recommended) or a separate screen/button.
2. Port 80 (plain address, recommended) vs 8080.
3. Re-encode everything as JPEG q 0.92, long side <= 1024 (recommended; matches the resize
   scripts) vs keep PNGs as PNG.
4. Same name already there: save as "name (2).jpg" (recommended) vs overwrite.
5. Serve from the menu loop (recommended, no thread) vs a background thread.

Effort guess: ~400-500 lines of C + a ~100-line page; moderate. Networking is only really
testable on hardware, but the host build of the server covers most of the logic.
