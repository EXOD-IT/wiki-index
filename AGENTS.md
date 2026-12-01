# wiki-index: install in a project

1. Copy `wiki_index.py` to `scripts/`, or add this repo as a submodule.
2. Run `python3 scripts/wiki_index.py docs`. Show the hints to the user. Restructure only if they agree.
3. Run `python3 scripts/wiki_index.py docs --install`. Hooks aren't cloned: once per clone.
4. Teach the project's agents to use it, with the paths fixed:
   - Claude Code: copy `SKILL.md` to `.claude/skills/wiki-index/SKILL.md`.
   - Other agents: paste the body of `SKILL.md` into `CLAUDE.md` or `AGENTS.md`.

For code, index one area (`src/`), not the whole repo.
