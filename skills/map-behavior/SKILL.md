---
name: map-behavior
description: Map expected states, transitions, and acceptance scenarios for a complex software flow. Use when asked to map or clarify behavior before implementation or debugging, especially around failure, cancellation, or recovery.
---

# Map feature behavior

Work with one agent. Map one flow in chat by default. Read relevant project
guidance, code, tests, and behavior notes linked from the guide or the request.
A mapping request authorizes inspection. Edit the app only when implementation
is in scope.

Use the [project notes reference](references/project-notes.md) when you need
to find a related note or save the map.

## Describe the flow

State where the user starts and what they are trying to accomplish. Use terms
the user recognizes. Separate intended behavior from implemented behavior.
Label code-derived observations as inferred when you have not run the flow,
and surface conflicts with the stated requirements.

Describe simple paths in a few lines. For branching behavior, use a compact
table with columns for current state, trigger and condition, next state, and
observable result. Include system events that matter, such as an operation
finishing or failing.

Include success and the relevant ways the flow can fail or be interrupted.
Consider cancellation, retries, stale results, and reload when the feature
involves them. Identify what must remain true throughout, such as keeping
saved data intact until confirmation succeeds. Distinguish cases with the
same visible state if the next action would behave differently.

## Make it checkable

Walk the important paths from the starting state. Check project evidence first.
For a consequential open choice, name the affected scenario, explain how the
answer changes it, and ask one focused question at a time. Leave that outcome
undecided until agreed. State low-risk, reversible assumptions and proceed.
Revise the affected scenarios when the user corrects the map.

Hand back a few acceptance scenarios with a starting condition, an action
sequence, and an observable outcome. Separate agreed expectations from open
decisions so implementation or review can reuse them. For a suspected bug,
give the triggering sequence and distinguish expected from observed behavior.
Report any checks actually run.
