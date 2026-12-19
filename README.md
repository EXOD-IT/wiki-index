<div align="center">

# wiki-index

**One grep-able line per doc, so AI agents find the right file in one search.**

[![test](https://github.com/EXOD-IT/wiki-index/actions/workflows/test.yml/badge.svg)](https://github.com/EXOD-IT/wiki-index/actions/workflows/test.yml)
[![Python 3.8+](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/)
[![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](wiki_index.py)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](LICENSE)

</div>

`wiki-index` writes an `INDEX.md` for an LLM wiki, the pattern from [Andrej Karpathy's LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): a folder of markdown that an agent like Claude Code or Codex writes and keeps up to date. Every doc or code file gets one line with its path, summary, tags, keywords and status.

```console
$ grep -i backup docs/INDEX.md
- [Backups](guides/backup.md) — How nightly database backups are made and restored. · #billing #prod · kw: backup, restore, pg_dump · active · 2026-12-01
```

- 🔎 **For agents:** one `grep` returns the right path and its summary. No need to list folders or open files to find a doc.
- 🔄 **Never stale:** the index is built from the docs themselves, and a pre-commit hook rebuilds it.
- 🔌 **Plug and play:** one file, Python 3.8+, no dependencies. Works on docs without frontmatter.

## When it helps

Frontmatter does most of the work. If every doc starts with a title, summary and keywords, an agent can `head` all files and find its way; in a test on 91 such docs, the index gave no gain. The index pays off with many or large docs, with docs without frontmatter, with stale information (`status`), and for code. The `--check` that keeps it complete helps either way.

Test results and setup advice: [LESSONS.md](LESSONS.md).

## Quick start

**With an agent.** Tell it:

> Set up wiki-index from https://github.com/EXOD-IT/wiki-index for `docs/`.

It follows [AGENTS.md](AGENTS.md) and installs [SKILL.md](SKILL.md), so later sessions know how to search and write the docs.

**By hand.** Copy [`wiki_index.py`](wiki_index.py) into your repo, for example to `scripts/`, then:

```bash
python3 scripts/wiki_index.py docs            # write docs/INDEX.md
python3 scripts/wiki_index.py docs --check    # exit 1 if INDEX.md is stale (CI)
python3 scripts/wiki_index.py docs --install  # pre-commit hook that keeps it fresh
python3 scripts/wiki_index.py --test          # run the built-in tests
```

## Example

`docs/guides/backup.md`:

```yaml
---
title: Backups
summary: How nightly database backups are made and restored.
tags: [billing, prod]
keywords: [backup, restore, pg_dump]
status: active
updated: 2026-12-01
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

- [Backups](guides/backup.md) — How nightly database backups are made and restored. · #billing #prod · kw: backup, restore, pg_dump · active · 2026-12-01

## scripts/

- [backup.sh](scripts/backup.sh) — Nightly database backup, kept for 30 days.
```

This repo indexes itself too: see [INDEX.md](INDEX.md).

## Rules

- **Markdown:** frontmatter `title`, `summary` (or `description`), `tags`, `keywords`, `status`, `updated`. All optional. Without them: the first `# H1` and the first paragraph.
- **Tags** say what a doc applies to (project, component, environment), so `grep '#billing'` narrows a search. `status` and `updated` let agents drop old info: `grep -vE 'outdated|archived'`. Writing rules for agents: [SKILL.md](SKILL.md).
- **Code:** the comment at the top of the file, or a `/** */` or `"""` doc comment above an `export`. Files without one are listed by name only.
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

## Files

| File | For |
|---|---|
| [`wiki_index.py`](wiki_index.py) | The tool, including its tests |
| [`AGENTS.md`](AGENTS.md) | Install steps an agent follows |
| [`SKILL.md`](SKILL.md) | How agents search and write docs, installed into your project |
| [`LESSONS.md`](LESSONS.md) | Test results and advice for a new repo |

## License

[MIT](LICENSE) © [Exod](https://www.exod.nl)

---

<div align="center">

Made by [Exod](https://www.exod.nl)

</div>
