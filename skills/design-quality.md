# Design quality

## Ground the work

Use the user's brief and references for visual direction. Inspect the affected
screen, its nearest related screen, and the relevant project components and
tokens. For an existing product, preserve its identity and interaction patterns
within the agreed scope. For a substantial new surface, decide what the user
needs to notice first, what they should do next, and how the layout supports both.
Resolve consequential choices left open by the brief before committing to them.
For any digital product, start with [visual direction](design-visual-direction.md)
when seeking references or choosing its look, including palette and typography.
Use the [preview workspace](design-prototypes.md) when the user wants to try
alternatives or a working preview would help settle a consequential choice.
For a small, settled change, work directly on the existing surface.

## Look for decisions that serve the product

- Make hierarchy visible through type, spacing, alignment, and grouping. Give
  neighboring controls matching treatment when they do the same kind of work.
  Use a distinct treatment when the difference matters to the user.
- Keep text, imagery, and visual emphasis that explain something or help people
  act. Cut filler badges, redundant labels, and repeated card treatments where
  the content has no reason to be grouped that way. Judge each choice against
  the brief. Keep new UI free of decorative blue-purple gradients and emoji
  icons by default. Follow an explicit direction that calls for them and
  preserve user-entered content.
- Keep semantic controls, readable contrast, visible focus, and clear states.
  Use motion to communicate change or feedback and respect reduced-motion
  preferences. Check layout with realistic content before polishing details.

## Verify what people will see and use

For material visual or interaction changes, inspect the rendered result against
the brief. Exercise the changed interaction and the failure or boundary most
likely to affect it. A screenshot can show hierarchy and clipping. Use a real
interaction to check focus, target alignment, status changes, or recovery.
For browser work, use browser access available in the session or existing
project browser tests that exercise the relevant path. If neither is available,
use the evidence you can access and name the interactive checks still pending.
For a small change, verify the affected area. For critique-only work, report
the concrete issue, its user impact, and the evidence. State what remains
unverified when a relevant screen or interaction cannot be exercised.

For requested feedback from different user perspectives, use
[User Walkthrough](user-walkthrough/SKILL.md). Carry forward the brief and any
annotations, and follow its approval and replay steps.
