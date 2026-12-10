# Docs and repo cleanup (after 1.5)

Date: 2026-11-19
Type: completed deliverable (documentation/repository work)

Post-release repository moves, wiki setup, and docs audit before the records migration.

## Work log

- 2026-11-16: notes repo moved: notes/ -> ignore/claude/ (the global rule's location; location override dropped from CLAUDE.local.md). Paths updated in CLAUDE.local.md, mkdocs.yml (docs_dir claude), wiki pages, memory, and comments in source/tesscut.c + source/external/stb_image.h. Older history entries keep the old notes/ paths. Next: one repo covering all of ignore/ (text only), to discuss.
- 2026-11-16: one repo for all of ignore/ (user): .git moved from claude/ up to ignore/ (history kept; notes now under claude/), ignore/.gitignore skips binaries, *.txt (tool output; except temp/irregular_research/README.txt), site/, 3ds_junkdraw/. Now tracked: changelogs, testing lists, mkdocs.yml, claude.sh, longflags.h, woodtools/, similarity/, temp/irregular_research/, quilt/*.py (copies of claude/tools/quilt). CLAUDE.local.md updated. User: project source shouldn't point into ignore/: path comments removed from source/tesscut.c and source/external/stb_image.h.
- 2026-11-16: user added remote origin (git.shsbs.xyz 3ds_jigsaw_private); standing permission to push on wrap-up only. CLAUDE.local.md repo note shortened.
- 2026-11-16: changelogs + testing lists moved into the wiki: claude/releases/ (index; linked from root index, plan, CLAUDE.local.md, release memory). CLAUDE.local.md 'ignore/ reference only' line reworded; memory: stale 'no uvx' line dropped, release memory says 'project repo's origin'.
- 2026-11-16: ignore/ paths removed from comments in source/wood/mazecut.h, source/wood/pottscut.c (tools/prescale_defaults.sh keeps reading ignore/defaultimages).
- 2026-11-16: wrap-up: wiki builds strict. Push FAILED (no ssh binary in the container; 4 commits unpushed) — earlier entry wrongly said pushed.
- 2026-11-16: push permission dropped: user pushes ignore/ themselves (no ssh in the container). CLAUDE.local.md updated.
- 2026-11-19: repo root moved from ignore/ back to ignore/claude/ (.git moved, history kept). Tracked extras moved into claude/tools/: claude.sh, longflags.h, similarity/simil.c, irregular_research/ (was temp/), woodtools/*.c -> tools/woodcut/; outer quilt/ dropped (identical to tools/quilt/). ignore/mkdocs.yml stays outside (copy in tools/). CLAUDE.local.md + doc paths updated.
- 2026-11-19: docs audit against the new global rules: strict build already clean. Added index.md to every tools/ subfolder (linked from tools/index.md); history's 3 backticked notes/*.md paths now also link the current pages; CLAUDE.local.md says to keep the 3ds_junkdraw checkout (uncommitted littlemenu fixes; docs-hub has only its docs) and to read junkdraw design docs from the docs-hub instead of its stale ignore/notes/.
