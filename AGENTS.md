# wiki-index: install in a project

Steps for an agent that installs wiki-index in a project.

1. If `docs/` already has an `INDEX.md` or its own index script, stop and ask the user. To run alongside it, set `"out"` in `docs/wiki-index.json`.
2. Copy `wiki_index.py` to `scripts/`. With a submodule instead, use its path wherever this says `scripts/wiki_index.py`.
3. If the docs already have frontmatter with other key names, map them in `docs/wiki-index.json`: `{"fields": {"title": "titel", "summary": "samenvatting"}}`.
4. Run `python3 scripts/wiki_index.py docs`. Show the hints to the user. Restructure only if they agree.
5. Run `python3 scripts/wiki_index.py docs --install`. The hook works on every branch and skips branches without the script. Hooks aren't cloned: once per clone.
6. Teach the project's agents. Claude Code: copy `SKILL.md` to `.claude/skills/wiki-index/SKILL.md`. Other agents: paste its body into `CLAUDE.md` or `AGENTS.md`. If you didn't use `scripts/` and `docs/`, change those paths in it.

For code, index one area (`src/`), not the whole repo.
