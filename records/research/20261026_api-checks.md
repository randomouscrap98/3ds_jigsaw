# libctru / citro2d API checks

Date: 2026-10-26
Type: research

Done by reading upstream source, not by running.
- `archive_getmtime(const char*, u64*)` in `3ds/archive.h` (old name `sdmc_getmtime` is gone).
- `__ctru_linear_heap_size`: weak global, default 0 (allocateHeaps.c). Set alone -> regular heap
  gets the remainder (master caps it at 96MiB, but the user's installed libctru evidently
  doesn't): on New 3DS (~124MB) that asked for ~104MB heap and panicked in svcBreak before
  main. Don't override; default split = N3DS 92MB heap/32MB linear, O3DS ~32/32.
- `C2D_DrawImageAtRotated`: x,y = center; positive angle = CLOCKWISE on screen (doc comment says
  otherwise; code maps (1,0)->(cos,sin) with y down).
- `C2D_DrawImageAt`: x,y = top-left.
- C2D_Prepare: depth test GEQUAL -> same-depth later draws overwrite.
- `C2D_PlainImageTint(.., blend=1)`: rgb = tint, alpha = tex alpha * tint alpha.
- Subtexture coords for row-0-first swizzled textures: top = 1 - y/H, bottom = top - h/H.
- GPU_RGBA8 texel as LE u32 = 0xRRGGBBAA (bytes A,B,G,R). C2D_Color32 is the reverse (vertex colors).
- `C3D_Tex.size` is a 28-bit bitfield (level 0 bytes). `C3D_TexSetWrap`, `C3D_TexFlush`, `GPU_CLAMP_TO_EDGE` exist.
- Text: `C2D_WithColor` (color vararg), `C2D_AlignCenter` (centers each line on x); TextParse = system font.
- `hidKeysDownRepeat`, `hidSetRepeatParameters(delay, interval)` exist.
- APT hooks: ONSUSPEND/ONRESTORE/ONSLEEP/ONWAKEUP/ONEXIT; `void (*)(APT_HookType, void*)`.
- ndsp: must `ndspChnWaveBufClear` before re-adding a still-queued wavebuf (Add ignores it otherwise).
- Makefile without icon -> 3ds_rules falls back to libctru default_icon.png.

## C-stick (checked 2026-10-26, libctru master)
- `hidInit` calls `irrstInit()` itself when `hidShouldUseIrrst()` (weak; default = APT_CheckNew3DS)
  (hid.c:35-39, 65-67); `hidScanInput` calls `irrstScanInput` and ORs in its keys (hid.c:177, 202).
- `hidCstickRead` is a macro for `irrstCstickRead` (irrst.h:48); returns zeroed position when irrst
  isn't running (old 3DS). No extra init needed.
- Circle Pad Pro on old 3DS: not used by default (hidShouldUseIrrst false). Overriding it might
  route CPP through ir:rst — untested/unknown.
- C-stick value range not checked; GAME_CSTICK_RANGE 146 is a guess (clamped).

## citro3d timing (checked 2026-10-26, citro3d master renderqueue.c / libctru os.h)
- `C3D_GetProcessingTime` = osTickCounter from `C3D_FrameBegin` to `C3D_FrameEnd` (may include
  FrameBegin's sync wait); `C3D_GetDrawingTime` = from `C3D_FrameEnd` to the GPU queue finishing.
  Both ms.
- `SYSCLOCK_ARM11` = SYSCLOCK_ARM9 * 2 (= 268111856); `svcGetSystemTick` declared in svc.h.

## ndsp (checked 2026-10-26, libctru master ndsp.h / channel.h / ndsp.c)
- `ndspSetCallback(ndspCallback, void*)`, `typedef void (*ndspCallback)(void*)`; runs on ndsp's
  own thread (created at prio 0x18).
- `NDSP_FORMAT_STEREO_PCM16` exists; `ndspWaveBuf` has `data_pcm16` in a union with `data_vaddr`;
  status values FREE 0 / QUEUED 1 / PLAYING 2 / DONE 3.
- `nsamples` doc: "PCM16=halfwords" — ambiguous for stereo; passing frames is right (correct pitch/speed on hardware, 2026-10-26).

## Scissor (checked 2026-10-26, citro3d base.c, citro2d base.h)
- `C3D_SetScissor(mode, left, top, right, bottom)` stores raw values, no screen transform
  (right/bottom exclusive). `C3D_SetViewport` (every target/scene change) disables scissor.
- `C2D_Flush()` exists; `C2D_SceneBegin` calls it. `C2D_TextGetDimensions(text, sx, sy, &w, &h)`.
- htons/htonl on devkitARM/libctru need <arpa/inet.h> (glibc gets them via <netinet/in.h>, so host builds and stubcheck miss it). Found by the user's 3DS build, 2026-10-27.
- 3DS sockets: close() right after a non-blocking send() resets the connection and drops unsent data (seen with curl against the 3DS: headers arrive, then "Connection reset by peer" mid-body). Do shutdown(SHUT_WR), read until the client hangs up (or ~2 s), then close. 2026-10-27.

- swkbd (libctru master, 2026-10-27): swkbdInit(state, SWKBD_TYPE_NORMAL, numButtons, maxTextLength),
  swkbdSetInitialText, swkbdSetHintText, swkbdSetValidation(state, SWKBD_NOTEMPTY_NOTBLANK, 0, 0)
  (static inline), swkbdInputText(state, buf, bufsize) -> SwkbdButton; SWKBD_BUTTON_CONFIRM ==
  SWKBD_BUTTON_RIGHT (2 buttons: left = cancel). Output is UTF-8.

- osSetSpeedupEnable (libctru master, 2026-10-27): sets __ctru_speedup, then
  __ctru_speedup_config(): ptmSysmInit, PTMSYSM_ConfigureNew3DSCPU(enable ? 3 : 0), ptmSysmExit.
  Callable any time, any number of times. aptWaitForWakeUp calls __ctru_speedup_config() again
  after a wake-up (HOME/sleep), so the current setting survives.
- LightEvent (libctru synchronization.c, master, checked 2026-10-29): RESET_ONESHOT Signal on CLEARED sets SIGNALED_ONESHOT (kept until a Wait/TryWait consumes it; Signal while already signalled is a no-op). Wait blocks via ARBITRATION_WAIT_IF_LESS_THAN 0, so no lost wakeup. LightEvent_WaitTimeout exists.

## Shapes (checked 2026-10-29, citro2d include/c2d/base.h)
- `C2D_DrawTriangle(x0,y0,clr0, x1,y1,clr1, x2,y2,clr2, depth)`, `C2D_DrawLine(x0,y0,clr0, x1,y1,clr1, thickness, depth)`,
  `C2D_DrawCircleSolid(x,y,z,radius,clr)` (static inline). Used for the overlay music icons.
- `ndspChnReset` (checked 2026-10-29, ndsp-channel.c) resets mix[0]=mix[1]=1, rest 0 (plus rate, format, interp): set the mix again after it.
- GPU_RGBA5551 (checked 2026-11-08 by a research agent; 3dbrew 403'd): libctru gpu/enums.h GPU_RGBA8 0,
  GPU_RGB8 1, GPU_RGBA5551 2; tex3ds encode.cpp packs `R5 << 11 | G5 << 6 | B5 << 1 | A1` as a
  little-endian u16 (RGBA8 = u32 0xRRGGBBAA); citro3d texture.c fmtSize 16 bpp -> 1024² = 2 MiB;
  same 8x8 Morton tiling for every non-ETC format (tex3ds swizzle.cpp, no per-format branch).
- GPU_RGBA4 (= 4) bit layout R<<12 | G<<8 | B<<4 | A, little-endian u16, assumed by analogy with the
  checked RGBA5551 (tex3ds packs high to low); NOT checked upstream.
