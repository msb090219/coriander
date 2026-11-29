---
name: design-desktop
description: Design or critique a desktop application's windows, navigation, dialogs, or feedback states, including PySide6 and Qt Widgets. For UI rendered in the browser or a PWA, use the web-app workflow.
---

# Design a desktop interface

Work with one agent and apply [Design quality](../design-quality.md). Match the
deliverable to the request. For a critique, work read-only.

## Design for the window and workflow

Identify which view people work in, which commands they need while working, and
what remains available when the window shrinks or a task is busy. Use the
project's widgets and the target platform's conventions for shortcuts, focus,
menus, and dialogs. Prefer system typography and the project's icon family for
standard controls. Apply custom fonts, icons, or accent colors where the
product's visual direction calls for them, and verify them at the intended
display scale. For custom controls, check that the accessible name and state
convey what the control does without relying on its icon or color.

Keep focus and selection predictable when panels collapse or change. Put device
or operation status where the person can see it while working. Offer actions
such as Retry in the states where they apply. Keep cancellation and recovery
tied to the real operation and its data safeguards.

For PySide6 or Qt Widgets, read [window layout and navigation](references/qt-window-layout.md)
for resizable panes, sidebars, or custom icons. Read
[progress and recovery](references/qt-progress-and-recovery.md) for slow
operations, cancellation, or hardware interruptions.

## Check the desktop app

For meaningful changes, inspect the running window at its ordinary size and
exercise the relevant minimum size or display scaling. Check the keyboard path,
visible focus, and the failure or interruption that matters to the workflow.
Distinguish offscreen checks of widget behavior from native rendering, and
distinguish simulated device states from physical hardware verification.
