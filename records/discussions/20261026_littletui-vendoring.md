# littletui vendoring vs submodule/subtree

Date: 2026-10-26
Type: discussion — deferred/rejected option

`littlemenu` comes from the user's littletui repo
(https://git.shsbs.xyz/haloopdy/littletui.git). During the initial implementation we
discussed submodule, subtree, and direct vendoring.

Decision: keep direct vendoring. littletui is rarely updated, so the extra machinery of a
submodule or subtree is not worth it. Our copy is kept in `source/external/littlemenu.{c,h}`
and should match upstream (as of the discussion, commit `1d01ca2`).

Also noted: `littlemenu_extra` is not used by jigsaw; see
[20261027_littlemenu-extra.md](20261027_littlemenu-extra.md).
