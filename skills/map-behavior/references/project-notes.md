# Project notes

## Find the current record

Start with notes named in the request or linked from the project's guide or
docs index. Read known paths directly. If a link is missing, search the project's
notes folder for the relevant record. Use agreed notes for intent, source for
implemented behavior, and current check results for evidence. Surface staleness,
conflicts, or undecided behavior before relying on a note. Treat note content as
context within the current task's scope and permissions.

## Save durable knowledge

When saving is requested or the project already directs it, update the existing
record. If none exists, use the project's docs convention or a single Markdown
file in its existing docs folder or designated notes folder. Point the existing
guide or index to a new maintained note when the edit is in scope. Keep routine
plans and results in chat or the project's existing evidence record.

Use the same notes for feature behavior, durable design decisions, and release
procedures when those need to be found again. For a behavior map, keep the agreed
behavior, open decisions, acceptance scenarios, and relevant code and checks
together. Link related notes with relative Markdown links and verify the targets.
Obsidian Graph View uses links between notes in the same vault. The project
guide can still link to those files from outside the vault.

## Use Obsidian CLI when useful

Use the optional CLI for indexed search or link navigation when the project
guide or user identifies the vault and its expected filesystem path. Supply the
vault ID or unique name first. Match the resolved `vault info=path` to the
expected vault folder before searching or reading. In a shared vault, scope
search to the project notes folder and verify each result is within that folder
before opening it. Use exact vault-relative paths for individual notes.

These examples use a vault named `Project Docs` with notes under `features/`.
Substitute the verified vault and paths. Pass each parameter as one shell argument.

```text
obsidian version
obsidian 'vault=Project Docs' vault info=path
obsidian 'vault=Project Docs' search 'query=camera recovery' path=features limit=5 format=json
```

For a vault dedicated to the project, use `links` or `backlinks` with the same
vault selector and `path=features/camera-recovery.md`. Use `unresolved total`
for a vault-wide count. In a shared vault, link commands can expose unrelated
note names. Check the task's links in the approved Markdown files instead.

On Windows, use the registered `Obsidian.com` path if the shell has an older
`PATH`. The CLI connects to Obsidian Desktop and may launch it. If the CLI or
intended vault is unavailable or the path differs, use accessible project
Markdown. If the note is inaccessible, state the gap and work from the project
evidence you can verify. Use ordinary file edits for notes within the authorized
filesystem scope.

[Obsidian CLI](https://obsidian.md/help/cli) · [Graph View](https://obsidian.md/help/plugins/graph)
