# Coriander

![Coriander banner with a green leaf and white wordmark](assets/banner.png)

Coriander is an 11-skill toolkit for Codex and Claude Code. It helps one
coding agent plan and build features, debug from evidence, compare designs,
review changes, and check release readiness.

## Install

### Codex

```sh
codex plugin marketplace add msb090219/coriander
codex plugin add coriander@coriander
```

Open a fresh chat in your project and try `$coriander:change`. For example,
ask for a feature plan with one observable acceptance check.

### Claude Code

```sh
claude plugin marketplace add msb090219/coriander
claude plugin install coriander@coriander
```

Open Claude Code in your project and select `/coriander:change`.

## Choose a skill

| Task | Skill |
| --- | --- |
| Plan or build a feature | [`change`](skills/change/SKILL.md) |
| Investigate a bug | [`debug`](skills/debug/SKILL.md) |
| Establish project guidance | [`onboard`](skills/onboard/SKILL.md) |
| Make a correction last | [`correct`](skills/correct/SKILL.md) |
| Clarify a complex flow | [`map-behavior`](skills/map-behavior/SKILL.md) |
| Review a diff | [`review`](skills/review/SKILL.md) |
| Check shipping readiness | [`release`](skills/release/SKILL.md) |
| Design a public site, browser app, or desktop app | [`design-website`](skills/design-website/SKILL.md), [`design-web-app`](skills/design-web-app/SKILL.md), [`design-desktop`](skills/design-desktop/SKILL.md) |
| Try a flow from the user's perspective | [`user-walkthrough`](skills/user-walkthrough/SKILL.md) |

Start with one skill. Use your project's own commands and acceptance checks.
The [project guide template](templates/AGENTS.md) helps record those details.
For a comparison or working demo, use the [shared preview guidance](skills/design-prototypes.md).

## Project instructions and tools

Both hosts share the same [skill files](skills/). Keep shared project rules
in `AGENTS.md`. If the project uses `CLAUDE.md`, it can import `@AGENTS.md`
and add any Claude-specific instructions. [Claude Code project instructions](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools)

MCP connections are optional and configured in each host. Use available
browser tools or existing project tests, public design catalogs, and local
Markdown notes. [Codex MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) · [Claude Code MCP](https://code.claude.com/docs/en/mcp)

[Sources and attribution](docs/sources.md)
