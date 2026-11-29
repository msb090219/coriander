# Choose a visual direction

Use this workflow for visual choices across digital products, including
websites, browser apps, desktop apps, and mobile apps.

## Start with the user's vision

When a new or revised visual direction is in scope, read the brief and
established choices first. If the vision is open, ask before curating options.
Start with how the user wants the outcome to feel and any colors they want
to use or avoid. Ask what they like about a reference when it matters. Use
the audience and one real screen or workflow to ground the options.

If the vision is already clear or the user delegates it, proceed from that
direction. Reuse project tokens, type, and icons for ordinary edits.

## Find references

Start with any references the user provides. When asked for inspiration or
when a substantial design decision is open, find two or three examples that
address the same user task or page purpose. Choose the source by the question:

- [One Page Love](https://onepagelove.com/inspiration) for landing pages and
  sections such as heroes, pricing, and product demos. Use its
  [MCP](https://onepagelove.com/mcp) if connected. Query with public, generic
  descriptions. The public gallery also works for browsing.
- [Siteinspire](https://www.siteinspire.com/) for whole sites, typography,
  portfolios, and editorial layouts.
- [GOV.UK Design System](https://design-system.service.gov.uk/patterns/) for
  task patterns such as forms, validation, and confirmation.

## Show the references

Present external designs as suggestions for the user to review. Give each
reference a direct link to the original page or relevant section and a short
note on the idea worth considering. Check the live example when the idea
depends on an interaction or responsive behavior.

For each recommended palette, link to a preview of those exact colors. Use
the palette tool's share link when available and check that it opens the
intended swatches. For a custom palette without a share link, use a clickable
swatch preview when the client supports it. Include hex values and their
roles so the user can inspect the colors either way.

For each recommended font, link to its family specimen in Google Fonts or
the source foundry and name its proposed role. For a pairing, link both
families and use the same sample text to make the options comparable.

Show a labeled screenshot preview when useful and available. A small
comparison artifact can put the previews and links side by side. When only
links are available, name the section or visible detail to look at. If you
provide an original project mockup, label it as a proposed direction.
Keep the product read-only on an inspiration-only request and end with the
suggestions.

## Propose a direction

When a visual direction is open, curate enough distinct palette and type
combinations to cover the choices that fit the user's vision. Use equivalent
real content, controls, and dimensions to compare them. Explain the practical
difference per option. For interactive comparison, use
[design prototypes](design-prototypes.md).
Let the user choose before implementing a material design change, unless
they have delegated that decision. State any assumption and apply the ideas
using the project's own composition, assets, and copy.

## Palette, type, and icons

- **Color.** Assign roles such as background, surface, text, muted text, and
  primary action. Add state colors when used. Use [Leonardo](https://leonardocolor.io/)
  to explore accessible palettes. Measure actual text and background pairs and
  important UI indicators in the shipped themes. Use the applicable WCAG AA
  criteria for [text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
  and [non-text elements](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html).
- **Type.** Preview candidates using the product's actual copy and languages at
  representative widths and sizes. Pick a family for its reading role and
  character. Add a second family when it contributes a clear distinction.
  Check fallback, weights, and glyph coverage. [Google Fonts](https://developers.google.com/fonts/)
  is a catalog of open-source families. [Fontsource](https://fontsource.org/docs/getting-started/introduction)
  is an option for bundling and self-hosting selected fonts.
- **Icons.** Use the project's icon family or choose one coherent set. Match
  stroke, weight, and size. Give icon-only controls accessible names and use
  labels when the meaning may be unclear. [Iconify](https://icon-sets.iconify.design/)
  lists individual set licenses and offers SVGs, including
  [Lucide](https://lucide.dev/license). Check and retain applicable notices.

A connected [Google Design MCP](https://developers.google.com/design-mcp/overview)
can suggest Material color roles and look up Google Fonts and Material Symbols.
These candidates can inform browser, desktop, and mobile design. Map the colors
to the product's own roles and choose fonts and icons that fit the target
platform's controls, scaling, and asset formats.
If configured, use [Leonardo MCP](https://leonardocolor.io/ai-tools.html) for
contrast-led palettes, [Fontpool](https://github.com/travisvaleri/fontpool) to
search font catalogs, or a [community Iconify MCP](https://github.com/imjac0b/iconify-mcp-server)
to search a specific icon family. Use lookup tools for recommendations.
Verify candidates in the rendered product. The direct tools and catalogs
above also work for discovery. Keep chosen assets in the project's normal
asset pipeline when licensing permits.
