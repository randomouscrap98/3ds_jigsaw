# Records migration

Date: 2026-12-10
Type: completed deliverable (repository/documentation migration)

Migrated the old AI-maintained notes tree under `ignore/claude/` into the records layout,
then retired that tree. The old tree mixed a chronological log, a pending-work file,
current-state architecture notes, research pages, finished design plans, release notes and
scratch tools. The new layout keeps what maps cleanly and deliberately drops the rest.

## Result

```
records/
  .gitignore              # ignores private/
  history.md              # index of all reports/research/discussions
  todo.md                 # cleaned open-work snapshot
  reports/                # ten migrated/created reports
  research/               # six migrated research pages
  discussions/            # eight split-off shelved/declined discussions
  private/                # local only, not committed
    tools/                # scratch research tools kept from ignore/claude/tools/
```

## Mapping

| Old location | New location |
|---|---|
| `ignore/claude/history.md` | split into release reports; new index is `records/history.md` |
| `ignore/claude/plan.md` | `records/todo.md`, pruned against the history |
| `ignore/claude/archive/refactor-1.2-pieces.md` | `records/reports/20261027_refactor-1.2-pieces.md` |
| `ignore/claude/archive/webupload-plan.md` | `records/reports/20261027_webupload-plan.md` |
| `ignore/claude/releases/CHANGELOG-1.1..1.5.md` | appended to the matching release reports as “Release notes (as posted)” |
| `ignore/claude/releases/TESTING-1.2..1.5.md` | appended to the matching release reports as “Hardware test checklist at release” |
| `ignore/claude/research/*.md` | `records/research/YYYYMMDD_*.md`, date-prefixed |
| `ignore/claude/architecture/` | dropped (user: possibly stale) |
| `ignore/claude/tools/` | `records/private/tools/` (local only) |
| `ignore/claude/releases/index.md` | dropped; release reports cover it |
| `ignore/claude/index.md` | dropped; `records/history.md` and this report explain the layout |
| `ignore/claude/.gitignore` | replaced by `records/.gitignore` (private only) |

### Reports

- [Release 1.0](20261026_release-1.0.md) — initial build through v1.0.0.
- [Release 1.1](20261027_release-1.1.md) — music, selection, drawlist.
- [Release 1.2](20261027_release-1.2.md) — random cut, whimsies, upload, overlays.
- [1.2 refactor design](20261027_refactor-1.2-pieces.md) — old archive design/status page.
- [Wi-Fi upload plan](20261027_webupload-plan.md) — old archive design page.
- [Release 1.3](20261031_release-1.3.md) — maze, Random Rect, cut preview, music upload.
- [Release 1.4](20261104_release-1.4.md) — tessellation styles and top-screen mode.
- [Release 1.5](20261109_release-1.5.md) — high counts, resolutions, tray, hints.
- [Docs and repo cleanup](20261119_docs-and-repo-cleanup.md) — post-1.5 wiki/repo moves.

### Research

- [API checks](../research/20261026_api-checks.md)
- [littlemenu bugs](../research/20261026_littlemenu-bugs.md)
- [Wood cuts](../research/20261030_wood-cuts.md)
- [Piece limit](../research/20261107_piece-limit.md)
- [ETC1 experiment](../research/20261108_etc1.md)
- [stb_image patches](../research/20261109_stb-image-patches.md)

### Discussions

The old `plan.md` had one mixed “ideas/declined” pile. It was split by topic and date:

- [littletui vendoring](../discussions/20261026_littletui-vendoring.md)
- [Completion behavior](../discussions/20261026_completion-behavior.md)
- [Random wild cut](../discussions/20261027_random-wild-cut.md)
- [Swirl / convoluted cut](../discussions/20261027_swirl-convoluted-cut.md)
- [Confirm line truncation](../discussions/20261027_confirm-line-truncation.md)
- [littlemenu_extra](../discussions/20261027_littlemenu-extra.md)
- [Flower tessellation](../discussions/20261101_flower-tessellation.md)
- [Gryphon and tessellation patterns](../discussions/20261103_gryphon-and-tessellation-patterns.md)

## Plan cleanup

`plan.md` was stale in several places; `todo.md` was rebuilt rather than copied.

Removed as done or superseded:
- the 1.2 refactor status (all three steps completed and tested);
- Random Rect testing, overlay/coloring speed, maze/hex/tessellation hardware checks,
  tray, high piece counts and resolution work that shipped in 1.3-1.5;
- the old 2000x2000 photo memory test (covered by the 1.5 stress tests);
- the Notes-wiki restructure (superseded by this migration).

Kept as open work:
- the notebook design;
- the desktop-port investigation;
- Diamond tessellation style and more patterns;
- thumbnail cache, music list/delete, bigger table, contrast option, puzzle-list table;
- remaining upload/rename edge cases;
- unresolved hardware/library questions (music click, ndsp reuse, savewriter calls,
  C-stick range, Circle Pad Pro, Windows resize script);
- the wood-cut resume point and user-marked maze settings.

Moved out of `todo.md` into discussions:
- random wild, swirl/convoluted cut, flower, Gryphon, confirm-line truncation, littletui
  vendoring, `littlemenu_extra`, and auto-framing on completion.

## Architecture and tools

`architecture/` was dropped at the user's request: it was dated 2026-10-26 and no longer
trusted as current-state documentation. Current behavior should be read from the code and
from the release reports/research where relevant.

`tools/` was kept but moved to `records/private/tools/` because it has no records category.
Committed records refer to the tool sources as plain paths/text, not as links into
`private/`.

## Cleanup and verification

- Old relative links in the migrated docs were rewritten to the new report/research/todo
  paths.
- The new `history.md` has one dated line per report/research/discussion document.
- `CLAUDE.local.md` now points at `records/` instead of `ignore/claude/` and notes that
  `records/private/` is local-only.
- All relative Markdown links in committed records resolve.
- The generated wiki output (`ignore/site/`) and its now-orphaned `ignore/mkdocs.yml` config
  were removed as well.
- `ignore/claude/` was removed after the migration; this also removed its separate `.git`
  directory (see the note below).

## Note on the old git history

`ignore/claude/` was its own git repository. Removing the folder also removed its `.git`,
so the old commit history, branches and tags are not part of the new records. The document
contents are preserved in this migration, but the VCS history is not.

The old remote was `git.shsbs.xyz/.../3ds_jigsaw_private`; anything pushed there may still
exist and can be cloned separately. Unpushed local commits are not recoverable from inside
this container.
