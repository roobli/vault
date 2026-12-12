# @roobli/vault

A folder of Markdown notes, kept as memory that a person and their agents
share. The notes stay plain files in git; this package adds one link resolver,
an index that can always be rebuilt, a record of what was read, scoped access
for agents, recall, link suggestions, and proposals that wait for the person.

No runtime dependencies. Node 22.13 or later (it uses `node:sqlite`), and it
runs the same inside Electron, so Noto can embed it.

The design, with every file format and the access model, is in
[docs/design.md](docs/design.md).

## Use

```sh
pnpm install && pnpm build
alias noto-vault="node $PWD/bin/noto-vault.mjs"

cd ~/my-vault
noto-vault init          # .noto/brain.yaml, .noto/access.yaml, .noto/scripts/
noto-vault index         # about 9 s for 8,000 notes the first time, under 100 ms after
noto-vault recall "what did we decide about index names"
noto-vault search 故障切换
noto-vault about beacon  # what links to a note, what it names, who read it, which agents see it
noto-vault suggest       # links the notes are missing, each with an id
noto-vault suggest --review               # one at a time: link it, never, skip; then apply the yes
noto-vault suggest --propose <id...>      # or name them, as a proposal to review
noto-vault suggest --dismiss <id...>      # never suggest these again
noto-vault proposals show <id>
noto-vault proposals accept <id>
noto-vault graph --out graph.json         # nodes with heat, edges with weights
noto-vault record write notes/plan.md     # say a note was written outside Noto (an agent's hook does this)
```

`noto-vault help` lists every command.

## Agents

An agent gets a key, and the key names what it may do:

```sh
noto-vault key add claude-code      # prints the key once, adds the principal to .noto/access.yaml
claude mcp add noto-vault -e NOTO_VAULT_ROOT=$HOME/my-vault -e NOTO_VAULT_KEY=<key> \
  -- node /path/to/vault/bin/noto-vault.mjs mcp
noto-vault key revoke claude-code   # takes its keys back; a running server refuses it on its next request
```

An editor changes the same file through `addAgent`, `revokeAgent` and
`setFolderSensitivity`. They edit only the lines they are about, in the
file's own indent, so its comments stay, and each edit is read back with
the server's parser before it is saved: if the file would mean anything
besides the asked-for change, nothing is written and a `PolicyEditError`
says which part to change by hand. `privacyMarks` names the folders a
pattern locks by name, and `noteSensitivity` says whether a note's own
frontmatter makes it stricter than its folder; neither opens the index.

A server stops serving a folder whose `.noto` was taken away (an editor
turning memory off moves it to the Trash): it answers that the folder no
longer keeps memory rather than opening the vault anew under no policy.

What an agent does is recorded under its name, never as yours: a server
under its key (or, started with `--owner`, under the name its client gives),
and the command line under `NOTO_ACTOR` or the agent that runs it (Claude
Code and Codex say so in their environment). An agent that edits notes
itself can say so too, with a hook after each edit; Note Info then lists it
beside the note's commits:

```json
{ "hooks": { "PostToolUse": [ { "matcher": "Read|Write|Edit|MultiEdit",
  "hooks": [ { "type": "command", "command": "node /path/to/vault/bin/noto-vault.mjs record --hook" } ] } ] } }
```

That goes in Claude Code's `settings.json`. It records only notes in a folder
that keeps memory, opens no index, and never fails the agent's step.

The MCP server speaks both the `initialize` handshake (2025-11-25 and earlier)
and per-request metadata (2026-07-28). Its tools are the eight verbs: `recall`,
`search`, `read`, `append`, `propose`, `write`, `link`, `supersede`, listed
only as far as the key allows. Without a key an agent reads what is `open`
and writes nothing.

## A vault's own rules

Every vault names things its own way. `.noto/brain.yaml` maps frontmatter
values onto the four kinds (log, note, card, decision) and sets the
half-lives and budgets. Anything more is a script in `.noto/scripts/`:

```js
export default {
  derive(note) {
    if (note.path.includes('/ref_')) return { source: 'heard' };
  },
  text(note) { return note.body.replace(/<!-- generated -->[\s\S]*?<!-- end -->/g, ''); },
};
```

Scripts run as code, so `.noto/` is never writable by an agent.

## Develop

```sh
pnpm verify                         # typecheck, tests, build
NOTO_VAULT_PROFILE=1 noto-vault index --full    # phase timings on stderr
```

## License

AGPL-3.0-only, as Noto is. See [LICENSE](LICENSE). A program that only talks
to `noto-vault mcp` or runs the CLI is a separate program. A program that
includes the package and is distributed, or a modified version offered to
people over a network, offers its source under the same license.

## Releasing

Bump `version` in `package.json` and move the changelog's Unreleased entries
under the new version, in a commit of its own (`chore(release): X.Y.Z`).
Tag that commit `vX.Y.Z` and push the tag: the release workflow publishes the
GitHub release with that version's changelog section as its notes, and fails
if the section is missing.
