# Project guide template

Adapt this into the target project's existing AGENTS.md. Replace bracketed fields
with verified facts and delete unused sections. Do not overwrite existing guidance
or leave invented commands. This template is not an executable check.
This is a menu, not a required layout: if the existing guide is sufficient, keep it.
Link maintained instructions instead of copying them. Keep dated test results and
environment observations in chat or an existing evidence record, not in this guide.

## Current product and code map

- Product: [what this app currently does and its supported platforms]
- Project notes, if used: [link to the maintained docs index or feature notes]
- Obsidian CLI, if used: [vault ID or unique name, expected vault path, and
  vault-relative notes folder. Keep machine-specific values in local guidance.]
- UI and entry points: [paths]
- Business logic and persistence: [paths]
- Tests: [paths]

## Commands

- Environment setup: [existing command and prerequisites]
- Run: [existing command]
- Fast edit checks: [how to select relevant tests, lint, or type checks]
- Final verification: [existing required commands]
- Package/build and release checks, when relevant: [existing commands and criteria]

## Constraints

[List only project-specific invariants: data compatibility, privacy, lifecycle,
module boundaries, or other behavior a change must preserve. Link to executable
checks where they exist. Keep historical proposals separate from current guidance.]

## Runtime acceptance

- Key feature: [user-facing name → how to reach it → owning code → how to verify
  it, including a relevant failure or recovery path]
- Repeatable check for a critical flow, if needed: [safe setup → action →
  expected result → cleanup]
- Safe test data/profile: [how to avoid modifying real user data]
- Human-only checks: [hardware, platform, or subjective acceptance and who runs it]

## Completion

Report changed behavior, commands actually run and results, and pending acceptance.
Use [existing task/evidence record, if any] instead of generating a new report for
each change. Source tests do not establish packaged or physical-device success.
