---
name: onboard
description: Inspect an existing software repository and establish concise project guidance, code ownership, verification commands, and human acceptance checks. Use for project onboarding or stale agent guidance, not a whole-repository audit or feature implementation.
---

# Establish project guidance

Use one agent. Give future changes a useful entry point. For inspection or a
proposal, do not edit the target; show guidance in chat or an authorized destination.
When edits are requested, merge into existing guidance, preserving local requirements.
Do not change install/discovery settings.

## Inspect enough to navigate

Read the README and applicable project instructions first, including `AGENTS.md`
and `CLAUDE.md` when present. Follow relevant imports and directory scopes.
Inspect build configuration, CI, and current work/testing guidance where relevant.
Locate feature owners, persistence, and tests through focused searches. Avoid
secrets, personal user data, generated artifacts, dependencies, and wholesale
historical-doc reading.

Trace a representative feature from its user entry point through its implementation
and checks, including shared paths such as storage or hardware lifecycle. Stop when a
future agent can locate the change path, select suitable checks, and identify
human acceptance. A small app may need only its entry point and test file inspected;
do not invent missing layers or turn onboarding into an audit or rewrite.

Separate current intent, implemented behavior, and historical evidence. Source
shows what exists, not necessarily what the user wants. Resolve relevant conflicts
only with supporting evidence; leave unresolved product decisions visible.

## Establish verification paths

Find existing commands, prerequisites, and working directories. Distinguish
fast edit checks from deeper checks used at task completion, in CI, or at release.
For a hard-to-verify critical flow, capture one repeatable path with safe setup,
user action, expected result, and cleanup. Distinguish discovered, executed,
and blocked checks. Label adapted commands and partial results.

Run a small meaningful baseline when safe. Inspect test setup first. In read-only
trials, use temporary outputs outside the target and disable repository caches and
bytecode where applicable; skip checks requiring target writes. Do not install,
download models, open capture, package, or alter user settings merely to onboard.
Name missing capabilities and concrete next checks instead.

## Keep only useful guidance

If the existing guide is sufficient, leave it unchanged. Otherwise update the
guide the project maintains. Where both hosts are used, keep shared guidance
in one file and preserve host-specific rules in their existing scope.
Select what matters to the project:

- Current scope and authoritative behavior references, with relevant conflicts.
- Feature names users recognize, how to reach them, and the code and checks that
  cover them. Link an existing feature map when it already supplies this context.
- Link the maintained docs index or notes folder. If the project uses the
  Obsidian CLI, verify the vault selector, vault root, and project notes path.
  Keep machine-specific paths and vault IDs in local guidance.
- Actual run/check commands and setup/packaging references when needed.
- Project-specific invariants and existing executable protection.
- Safe test data, human-only acceptance, task/handoff and completion requirements.

Link maintained manuals instead of copying them. Keep dated results, environment
availability, and inspection findings in chat or an existing evidence record, outside
the proposed guide. Do not create findings files or architecture manuals unless
requested or required. Identify external proposals as unapplied in their surrounding
record. Do not copy old release directions as current or remove useful rationale.

Check referenced paths and prerequisites. Report inspected scope, actual checks,
unresolved conflicts, and whether guidance changed or remains proposed. Reliability
and token savings remain unmeasured until guidance is used on real changes.
