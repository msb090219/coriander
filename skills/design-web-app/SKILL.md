---
name: design-web-app
description: Design or critique an interactive browser app or PWA, including planners, dashboards, editors, and settings. Use when the UI helps people complete work, manage data, or recover from a failed action.
---

# Design a browser app

Work with one agent and apply [Design quality](../design-quality.md). Match the
deliverable to the request. For a critique, work read-only.

## Design the task and its states

Start at the normal entry point. Identify the user's goal, what must stay
visible while they work, and how they know the action succeeded. For an existing
feature, inspect the normal flow and one relevant alternate state before
changing the UI. Reuse the app's interaction patterns where they fit, especially
for repeated actions. Use emphasis for the primary action, selection, or a
change that needs attention.

Identify the states the feature actually reaches. Keep input or navigation
context through a failure when recovery depends on it. Make actions visible
when needed, with usable names and focus states even for controls shown on
hover. Keep feedback close to the action or thing it describes. For gestures,
dialogs, forms, or data-heavy views, use the relevant part of the
[interaction checks](references/interaction-checks.md).

## Check the work in the browser

Run the primary flow with realistic data and take the branch most likely to
break it. Check the affected keyboard or pointer path, representative widths,
and any existing data the change could lose. Inspect the rendered state where
the decision matters, such as the confirmation, the drop target, or the error.
For phone layouts, exercise the relevant touch path, then check that the next
action is reachable when a menu or the on-screen keyboard is open. Identify
whether the check used browser emulation or a physical device.
Reuse the project's agreed behavior scenarios when they exist.
Report the result in terms of what the user could see, do, or recover.
