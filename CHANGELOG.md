# Changelog

All notable changes to `@roobli/vault`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Before 1.0 a minor release may
change the API; each entry says so when it does.

## [Unreleased]

## [0.2.2] - 2026-12-12

### Fixed
- A wiki link whose label pipe is escaped, `[[target\|label]]`, is read as
  one link to `target` labelled `label`. That is how a labelled link has to
  be written inside a table, and GitHub, Typora and Obsidian keep it in one
  cell; before, the reader took `target\` as the target and dropped the
  link, so it was missing from the index, its backlinks and relinking.
  `find` accepts the same form.

## [0.2.1] - 2026-11-18

### Added
- A link into a heading that is gone is marked `anchor_missing`. The index
  keeps the ids and block ids each note places beside its headings, and a
  link with an anchor is checked against the note it reaches: by GitHub's
  slug, by the heading text, by the last part of `#Part#Section`, by
  `<a id>` or `<span id>`, or by `^block`. Links into a changed note are
  checked again, so a renamed heading shows in the notes that link to it.
- `brain.yaml` takes `suggest.skip_from` (notes never asked to link) and
  `suggest.skip_to` (notes never offered as a target). In a vault of 8,000
  notes this took suggestions from 2,950 to 1,255 with none lost among the
  vault's own notes. A stale link is still offered wherever it is.
- `suggest --review` asks about `budget.daily_reviews` suggestions unless
  given `--limit`.

### Fixed
- A reader who can see a note but not one it links into no longer learns
  whether the hidden note has a given heading: a missing anchor counts only
  when the note it reaches is one the reader may see.
- A glob ending in a slash, such as `**/archived/`, means that folder at any
  depth, in `brain.yaml`, `access.yaml` and `ignore:` alike; it matched
  nothing before.
- Heading slugs that already end in a number repeat as github-slugger's do
  (`a`, `a-1`, `a` become `a`, `a-1`, `a-2`), matching `@roobli/md`.

### Performance
- The places a note offers are read once per note, so a full anchor check is
  linear in links plus headings; refreshing one note in an 8,341-note vault
  takes 36 ms.

## [0.2.0] - 2026-11-10

The first tagged release. A folder of Markdown notes kept as memory that a
person and their agents share, with the notes left as plain files in git.

### Added
- An index built from the files, their git history and the read events, and
  always rebuildable; one link resolver shared with Noto.
- The eight verbs, served from the shell (`noto-vault`) and over MCP:
  recall by the words of a question, link suggestions reviewed one by one
  with the no remembered, and proposals that wait for the person, which are
  never applied to a note that changed since they were made.
- Scoped access for agents: each agent sees only what its policy allows,
  under its own name, with folder and note privacy that says where it came
  from, and policy edits proven to mean only what was asked before saving.
- `about` for a note or a folder, `formatRecall` so an editor copies the
  context pack exactly as an agent gets it, and relinking after a move, each
  link rewritten in its own style.
- Recall tuning in `brain.yaml`, a second config tried beside the vault's own,
  eval runs kept with what they were measured under, and a weekly report
  written as plain Markdown from what the vault already keeps.
