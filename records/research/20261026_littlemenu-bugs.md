# littlemenu bugs and hazards

Date: 2026-10-26
Type: research

Upstream: https://git.shsbs.xyz/haloopdy/littletui.git (user's repo). Vendored directly
(decided 2026-10-26; submodule/subtree considered, not wanted for now). As of 2026-10-26,
jigsaw's `source/external/littlemenu.{c,h}` == littletui commit 1d01ca2 (which includes
fixes 1-5 and the extra/textbox fixes below). To update: copy files from upstream.
Line numbers below refer to the original junkdraw copy.
Tests: `source_test/test_littlemenu.c` (host). Verified against the unfixed original:
#1 and #3 segfault, #4 and #5 fail checks; all pass with the fixes.

## Fixed (2026-10-26) in jigsaw's `source/external/littlemenu.{c,h}`
1. **ACCEPT on empty menu derefs NULL** — `littlemenu.c:367`: `item` is NULL when
   `numitems == 0`. Fix: ACCEPT branch requires `&& item`.
2. **MOVE on empty menu sets current = -1** — `TUIMENU_LOOP_VALUE(current, +1, 0, -1, ...)`.
   Fix: MOVE/POSITION block requires `tm->numitems > 0`.
3. **NULL deref when `parent` is set manually** — `_TUIMENU_RESULT_ACCEPT` (`:288-290`) and
   `tui_menu_get_exit_parent` (`:259-262`) used `tui_menu_get_submenu(...)` unchecked.
   Fix: `oursub && ...` and `parent_sub && ...` (NULL = treat as non-temporary).
4. **`TUIMENU_CANCELRESULT` had `cancelled = 0`** (`littlemenu.h:143`). Fix: added `.cancelled = 1`.
   No behavior change through `tui_menu_run` (it already re-cancelled on result < 0).
5. **`tui_menu_result.depth` was always 0** (`:314`, computed as submenus *below* the deepest
   menu). Fix: now depth from root (count of `parent` links) of the menu that handled the
   action, computed before the action and assigned just before return (so callback results
   get it too). Documented on the struct field. Nothing used the old value.

## Fixed in junkdraw's `littlemenu_extra.c` (the only copy; jigsaw doesn't use it)
6. `tui_menu_alert_create_menu`: on push failure, `free(alertmenu)` without `tui_menu_free`
   leaked the items array (`:125-135`). Fix: `tui_menu_free(alertmenu)` before both frees.

## Fixed (2026-10-26) in junkdraw's `littletextbox.c` / `littlemenu_extra.c`
Repro'd with ASan on host before fixing.
11. **Stale wrap cache after alert text changes** — textwrap caches scan positions but only
    resets on config changes; extra rewrote `alert` in place without resetting. Seen: a
    one-line alert after another one-line alert reported height 2 (blank line); 3-line ->
    1-line still reported 3. Fix: `tui_menu_alert_create_menu` calls
    `tui_textwrap_reset(&tma.menu->alertwrap)` after `should_alert` writes the text.
12. **`tui_textwrap_height("")` NULL deref** — `findnext` returned before setting `last_next`,
    walk then read `*last_next` (littletextbox.c:90). extra never hit it (checks alert[0]).
    Fix: set `last_next` before the early return; `height` returns 0 for empty text.

`linkedlist.h`: read, no bugs found (only misuse, e.g. passing a node not in the list).

## Not fixed — hazards (only with odd widths)
7. `renderline` list edge: `strcpy(out, ui_listedge)` overflows if `width < strlen(listedge)`.
8. `renderline`: if `valuewidth > width`, `valuepos = out + (width - valuewidth)` points before `out`.

## Not fixed — pedantic / contracts
9. `return f();` inside void functions (`littlemenu.c:116`, `:184`, `littlemenu_extra.c:12`) —
   constraint violation in ISO C, GCC accepts.
10. extra: the "Yes" path destroys the menu returned by `work` with `destroy_malloc_menu`, so
    `work` must return a malloc'd menu (or NULL); one from `tui_menu_extra_new_submenu`
    would double free.
