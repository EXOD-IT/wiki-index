---
name: wiki-index
description: Find, add or move docs in this repo. Use before searching the docs and after changing them.
---

# Docs index

- Search with `grep -iE 'word|synonym|other-language-word' docs/INDEX.md`. Each line is one doc:
  path, summary, tags, keywords. Use single words, not phrases: `feature.?flag` also matches
  `feature-flags`. Don't read the whole file. A doc that isn't in the index doesn't exist.
- `INDEX.md` is generated. Never edit it. After adding, moving or renaming a doc, run
  `python3 scripts/wiki_index.py docs` and act on its hints.
- One topic per file, kebab-case name. Start with `# Title` and a one-sentence paragraph, or with
  frontmatter: `title`, `summary`, `tags`, `keywords`. Keywords are what someone would search for
  that isn't in the title: code names, synonyms, and terms in both languages if the docs aren't English.
- Folders: at most 3 levels deep. Make a subfolder when 3+ docs share a topic or a folder has more
  than 8 docs. Never a folder for one doc. Numbered series may stay flat.
- Code: start each file with a one-line comment saying what it is for.
- The project's own conventions (in `CLAUDE.md`, `AGENTS.md` or `docs/README.md`) win over these defaults.
