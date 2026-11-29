# Browser interaction checks

Use the section for the changed interaction. Start from the normal entry point
and use disposable data for writes.

## Drag and drop

Test the center and an edge of the visible target. Check what a hover or hold
does, where a release lands, and whether the preview stays legible under the
dragged item. If the interface changes during the drag, check that the new
targets accept drops. Exercise cancel and any existing undo. For an essential
drag action, check that people can also do it with clicks or taps and a keyboard.

## Dialogs and menus

Check the name and initial focus, the keyboard path to the relevant action,
and dismissal. Open from each materially different entry point. Return focus
to the opener when it still exists or to the control that makes sense for the
next action. For a destructive action, make the effect, scope, and recovery
options clear where the person confirms it.
If an action removes the opener or moves its item out of view, check where
focus lands and whether the dialog stays dismissed when the item reappears.

## Forms and saves

Trigger a relevant invalid input or failed save and confirm that the user can
find, correct, and resubmit it. Keep valid inputs when they can be retained
safely. Make saved, pending, and failed states distinguishable. If the change
affects data durability, confirm the expected value after reopening.

## Lists, tables, and search

Use representative content plus the case most likely to break the layout or
flow. Check long text, dense results, or no results as appropriate. Distinguish
an empty dataset from a search or filter with no matches. After opening and
returning from a result, check the expected query, filter, scroll, and focus.

[W3C dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
· [W3C dragging movements guidance](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html)
