---
name: wiki-index
description: Find, add or move docs in this repo. Use before searching the docs and after changing them.
---

# Docs index

## Search

- `grep -iE 'word|synonym|other-language-word' docs/INDEX.md`. Each line is one doc: path, summary,
  tags, keywords, status, date. Don't read the whole file. A doc that isn't in the index doesn't exist.
- Use single words, not phrases: `feature.?flag` also matches `feature-flags`.
- Narrow down by tag (`grep '#billing'`). Drop old info: `| grep -vE 'outdated|archived'`.

## Write

- One topic per file, kebab-case name. Start with frontmatter:

  ```yaml
  ---
  title: Short title
  summary: One sentence.
  tags: [billing, prod, backup]
  keywords: [pg_dump, restore, herstel]
  status: active      # active | plan | parked | outdated | archived
  updated: 2026-12-01 # the date the content was last checked
  ---
  ```

- **tags** say what the doc applies to: the project or component (`billing`, `ios-app`), the
  environment (`prod`, `home-lab`), then the topic. Reuse existing tags first:
  `grep -o '#[a-z0-9-]*' docs/INDEX.md | sort | uniq -c`.
- **keywords** are what someone would search for that isn't in the title: code names, synonyms,
  and terms in both languages if the docs aren't English.
- **status** and **updated**: set them when you write or check a doc. When something changes (a server
  goes off, a plan is dropped), update the status of every doc it affects.
- After adding, moving or renaming a doc, run `python3 scripts/wiki_index.py docs` and act on its
  hints. `INDEX.md` is generated: never edit it.
- Folders: at most 3 levels deep. Make a subfolder when 3+ docs share a topic or a folder has more
  than 8 docs. Never a folder for one doc. Numbered series may stay flat.
- Code: start each file with a one-line comment saying what it is for.

The project's own conventions (in `CLAUDE.md`, `AGENTS.md` or `docs/README.md`) win over these defaults.
