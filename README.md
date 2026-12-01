# wiki-index

Writes `INDEX.md` for an LLM wiki (Karpathy's pattern): one grep-able line per doc or code file.

- **For agents:** one `grep` returns the right path and its summary. No need to list folders or open files to find a doc.
- **Never stale:** the index is built from the docs themselves, and a pre-commit hook rebuilds it.
- **Plug and play:** one file, Python 3.8+, no dependencies. Works on docs without frontmatter.

## When it helps

Frontmatter does most of the work. If every doc starts with a title, summary and keywords, an agent can `head` all files and find its way; in a test on 91 such docs, the index gave no gain. The index pays off with many or large docs, with docs without frontmatter, and for code. The `--check` that keeps it complete helps either way.

## Use it

Tell your agent: *"Set up wiki-index from `<this repo>` for `docs/`."* It follows [AGENTS.md](AGENTS.md) and installs [SKILL.md](SKILL.md) so later sessions know how to use the index.

Or by hand:

```bash
python3 wiki_index.py docs            # write docs/INDEX.md
python3 wiki_index.py docs --check    # exit 1 if INDEX.md is stale (CI)
python3 wiki_index.py docs --install  # pre-commit hook that keeps it fresh
python3 wiki_index.py --test
```

## Example

`docs/guides/backup.md`:

```yaml
---
title: Backups
summary: How nightly database backups are made and restored.
tags: [db, ops]
keywords: [backup, restore, pg_dump]
---
```

`docs/scripts/backup.sh`:

```sh
#!/bin/sh
# Nightly database backup, kept for 30 days.
```

`docs/INDEX.md`:

```markdown
## guides/

- [Backups](guides/backup.md) — How nightly database backups are made and restored. · #db #ops · kw: backup, restore, pg_dump

## scripts/

- [backup.sh](scripts/backup.sh) — Nightly database backup, kept for 30 days.
```

## Rules

- **Markdown:** frontmatter `title`, `summary` (or `description`), `tags`, `keywords`. Without it: the first `# H1` and the first paragraph.
- **Code:** the comment at the top of the file, or a `/** */` or `"""` doc comment above an `export`. Files without one are only counted.
- **Files:** only files git tracks or has staged, so drafts stay out. Names starting with `.` or `_` (like `_TEMPLATE.md`) are skipped. A hand-made `INDEX.md` is never overwritten.
- **Hints** for doc folders, shown when the index changes. They never fail a run:
  - deeper than 3 levels
  - more than 8 docs
  - 3+ docs with the same name prefix
  - a folder with only one doc

  Numbered series (`ADR-001`) are exempt from the count and prefix hints.

## Config

Optional `wiki-index.json` in the indexed folder:

```json
{
  "out": "INDEX.md",
  "ignore": ["assets/", "drafts/"],
  "code": [".py", ".ts"],
  "fields": { "title": "titel", "summary": "samenvatting" }
}
```

`fields` maps your own frontmatter keys. All keys are optional.
