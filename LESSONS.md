# Lessons from testing

What we learned from letting AI agents install and use wiki-index on two real repos (2026-12-01). Read this before setting up a new repo.

## Results

| Repo | Without index | With index |
|---|---|---|
| App repo, 91 docs, all with good frontmatter | 11/11 right, 47k tokens | 11/11 right, 53k tokens |
| Infra repo, 146 files, frontmatter + status added | 11/11 right, 71k tokens, 50 KB read | 11/11 right, 61k tokens, 27 KB read |

- With good frontmatter in every doc, an agent can `head` all files and doesn't need the index.
- In a repo where some information is stale, `status` and tags made the difference. Without them the agent had to work out from scattered notes what was still true. With them it read it off the index line.
- One run per side: an indication, not proof.

## Do it right from the start

1. **Frontmatter on every doc from day one**, including a written `summary`. The fallback (first paragraph) often picks a useless line.
2. **Tags say what a doc applies to first:** the project, component or environment (`prod-server`, `home-lab`, `billing`), then the topic. A single grep on a tag then separates the scopes.
3. **Status:**
   - Use one of: `active | plan | parked | outdated | archived`.
   - `parked` = built but paused. Never built = `plan`.
   - When something changes (a server goes off, a project stops), update the status of every affected doc in the same commit. Otherwise the doc body still says "built and tested".
4. **`updated` = the date someone last checked the content**, not the last commit.
5. **One source of truth for the current state.** `CLAUDE.md` should point to it rather than repeat IPs and names, which drift.
6. **Code and config:**
   - Give each file a header comment, or it shows up by name only.
   - For infra repos, add `.yml` to `code` in `wiki-index.json`.
7. **Search:**
   - Use single words and alternatives in one go: `grep -iE 'flag|config|afstelling'`.
   - Use `feature.?flag`, not "feature flag", to match hyphenated keywords.
   - Drop old info: `| grep -vE 'outdated|archived'`.

## Decided against

- **A keyword register:** it made an earlier index 4× bigger, and grep already finds keywords on the doc's line.
- **Replacing an existing index silently:** stop and ask, or use `"out"` to run alongside it.

## Open ideas

- Code and config files could inherit the status of their folder's README.
- A strict mode that requires `summary`.
