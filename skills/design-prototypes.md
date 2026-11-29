# Preview artifacts

Use a preview when a comparison, feature demo, or focused reproduction will
help the user make a decision or try an important path. Name the question
and reuse the user's brief and constraints.

## Create or reuse the workspace

- Use one `.coriander-build/previews/index.html` per target directory. Use the
  directory the user names, or the project root for ordinary project work.
  Create the page on the first request that calls for an artifact. If it
  exists, update that page. Leave it out of product commits by default.
- For a new page, copy the bundled [workspace template](preview-workspace.html)
  with its sidebar, styles, and controls. Set its document and sidebar titles
  and replace `preview-id` with a unique workspace ID. Add each panel between
  the artifact markers as a `<section>`
  with a stable `id`, a `data-artifact` title, and `hidden`. Update an existing
  artifact by its ID. Keep the workspace ID and local address stable so
  browser-saved names, removals, and artifact links carry forward. The row menu
  can copy a local link, rename the artifact in this browser, or remove it from
  the workspace. Undo is available for the latest removal until reload. Edit
  the HTML title in the panel's `data-artifact` to change its default name.
- Use sample data. Scope styles to the artifact and use a sandboxed iframe
  with an opaque origin for standalone app demos. When local hosting is
  available, serve only the preview directory on loopback and verify the link
  before sharing it. Otherwise share the HTML file path and identify any
  checks you could not run. Save a durable copy when requested.

## Build the comparison or demo

- Start from the actual screen, its source, or a current capture. For an
  existing app, use the current design as the baseline. Keep its surrounding
  layout, labels, content, and styles so the options can be judged in place.
  Use the approved brief or mockup when the product is new.
- Reuse the app's components and styles when available. Use a static comparison
  for a visual decision and a working slice when behavior matters. For
  navigation, make the relevant destinations usable in context. Keep content
  and viewport consistent. Use sample data, isolate it from product data, and
  name any simulated behavior. Include extra states only if they could change
  the decision.
- Name artifacts after the questions they answer. Group related options in
  the same artifact by default and include options that show distinct tradeoffs.
  Inside the artifact, follow the user's preferences for layout and interaction.
  Otherwise, choose the presentation and controls that fit the task, such as
  side-by-side comparisons, toggles, or a scrolling page with several demo or
  test stations.
- For a mix-and-match color and type preview, let the user choose the palette,
  heading font, and body font independently. Use [visual direction](design-visual-direction.md)
  for swatches, specimen links, and contrast.

## Share and carry forward the decision

Check the controls and main path at the sizes and input methods that matter.
Label simulated behavior and keep real app or candidate verification separate.

Present the options and tradeoffs. Apply the chosen direction within the
authorized scope, or use the discretion the user has delegated. Verify the
implemented design in the actual app, especially native scaling, input, and
platform behavior.
