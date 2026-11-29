# Sources and adaptation decisions

Initial research: 24 November 2026. Links to main branches can change. These are
design influences, not bundled dependencies or a claim to reproduce their results.
The initial workflow is newly written; no upstream skill body or script is copied.
Before copying upstream text or code, record the exact revision and preserve the
applicable copyright and license notices.

| Source | Ideas to retain | Adaptation boundary |
| --- | --- | --- |
| [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack) and [talk](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) | Runtime evidence, repository quality, checks for recurring mistakes | No model routing, delegation, autonomous merging, or universal comment ban. README inspected; individual playbooks need review before copying. |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | Small complete changes, inspect callers, reuse, preserve safeguards | Installed 5.3.3 core skill inspected. No additional modes or global installation changes. |
| [Superpowers debugging](https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/SKILL.md) and [verification](https://github.com/obra/superpowers/blob/main/skills/verification-before-completion/SKILL.md) | Root-cause investigation and evidence supporting completion | Keep checks proportional; no repeated ceremony or review delegation. Files inspected during research. |
| [OpenAI's engineering account](https://openai.com/index/harness-engineering/) | Short project entry point, discoverable knowledge, executable boundaries | Case study, not a downloadable environment or a required architecture. |
| [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) | Improve guidance and tools after actual mistakes | No always-running agents requirement. |
| [Anthropic's agent harness account](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | Incremental completion and clear continuation context | No autonomous session infrastructure in the first version. |

Open upstream questions: which pstack procedures add value beyond the first skill,
which supporting tools they assume, and what their single-agent adaptation costs.

Core workflow refinement, 25 November 2026: the [edited talk account](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine#edited-transcript),
sections 2–4, informed feature maps, runtime checks tied to observable behavior,
and actionable diagnostics. The article has no revision identifier shown.
These are adaptations of ideas in original wording, with no upstream files,
scripts, or excerpts incorporated.

Behavior mapping, 25 November 2026: reviewed Lauren Tan's
[pstack statechart skill](https://github.com/cursor/plugins/blob/main/pstack/skills/statechart/SKILL.md)
(Git blob `18d653a810dfbb3ea35a6ed88bcfe8cb84f0a893`). The upstream
[MIT license](https://github.com/cursor/plugins/blob/main/pstack/LICENSE)
credits Lauren Tan, copyright 2026. Coriander uses its own instructions to
describe behavior in user terms and turn transitions into acceptance scenarios.
No upstream text, scripts, installation steps, or model-checking tools are bundled.

Change review, 25 November 2026: the standalone [Ponytail Review 5.3.3](https://github.com/DietrichGebert/ponytail/blob/96608e078b2d5ea607c5c3b8b5a54d1c1fba6846/skills/ponytail-review/SKILL.md)
informed tracing beyond the diff and ranking actionable findings by impact.
Engineering Suite Ponytail 2.0.0's simplicity pass, pinned in its upstream lock
to [Ponytail revision 356918e](https://github.com/DietrichGebert/ponytail/blob/356918eba965ee1eac64bd3a7f0dd02108350de5/skills/ponytail-review/SKILL.md),
informed looking for unused flexibility and suitable existing replacements.
Upstream is [MIT licensed](https://github.com/DietrichGebert/ponytail/blob/96608e078b2d5ea607c5c3b8b5a54d1c1fba6846/LICENSE),
copyright 2026 DietrichGebert. Coriander uses original wording and prioritizes
behavior and safeguards over reducing line count. No upstream files are bundled.

Desktop design, 26 November 2026: [Impeccable](https://github.com/pbakaus/impeccable/blob/main/skill/SKILL.src.md)
(Git blob `d05e013e7d57cd60bd99921f3b5814adfa1a301b`, Apache 2.0) informed
using the brief and project context. [Anthropic Frontend Design](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)
(Git blob `a5333457c414d20d625f307df945842c0952ecc3`, Apache 2.0) informed
purposeful visual choices. The living [W3C dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
informed the keyboard checks. The [Qt for Python 6 progress dialog docs](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/QProgressDialog.html)
informed the distinction between UI dismissal and stopping work. The Qt
reference links the other widget docs used. The guidance uses original wording
and includes no upstream snippets, scripts, or assets.

Design expansion, 29 November 2026. The Impeccable and Anthropic revisions
above also informed the distinction between public pages and work surfaces,
purposeful hierarchy, and decisions grounded in the supplied brief. The
following references informed narrowly scoped checks. Coriander uses original
wording and includes no upstream text, scripts, or assets.

| Source and revision | Idea used |
| --- | --- |
| [Impeccable Operate](https://github.com/pbakaus/impeccable/blob/main/skill/reference/operate.md), Git blob `5e4666de08f63f55c832c7bb2511cc9ad8068744`, [Apache 2.0](https://github.com/pbakaus/impeccable/blob/main/LICENSE) | Reuse familiar controls for repeated work and name task states by their purpose. |
| [gstack Design Review](https://github.com/garrytan/gstack/blob/main/design-review/SKILL.md.tmpl), Git blob `9fe5cd4859beef0d93a84ff62c008b9691eba90e`, [MIT, Garry Tan](https://github.com/garrytan/gstack/blob/main/LICENSE) | Check the rendered surface and exercise the states that matter. |
| [Emil Kowalski's Design Engineering](https://github.com/emilkowalski/skills/blob/main/skills/emil-design-eng/SKILL.md), Git blob `5155a4bf33e99028645dbdad4c049a3d209b1f21`, [MIT, Emil Kowalski](https://github.com/emilkowalski/skills/blob/main/LICENSE) | Tie motion to a useful response or state change, especially in repeated actions. |
| [W3C dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/) and [WCAG 2.2 dragging movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html), living guidance | Verify focus and dismissal, and provide a usable way to perform an essential drag action. |
| Qt 6.12 [layout](https://doc.qt.io/qt-6/layout.html), [accessibility](https://doc.qt.io/qt-6/accessible.html), and [high DPI](https://doc.qt.io/qt-6/highdpi.html) documentation | Use toolkit layouts, preserve keyboard access, and exercise scaling. |

Visual direction references, 29 November 2026. [Google Design MCP](https://developers.google.com/design-mcp/overview)
(overview updated 6 November 2026, CC BY 4.0 documentation),
[Leonardo](https://leonardocolor.io/), [Google Fonts](https://developers.google.com/fonts/),
[Fontsource](https://fontsource.org/docs/getting-started/introduction), and
[Iconify's catalog](https://icon-sets.iconify.design/) are linked to their living
public documentation or tools. Fonts and icon sets carry their own licenses.
Optional local lookups reference the maintainers' documentation for
[Leonardo MCP](https://github.com/adobe/leonardo/tree/main/packages/mcp),
[Fontpool](https://github.com/travisvaleri/fontpool), and the community
[Iconify MCP](https://github.com/imjac0b/iconify-mcp-server). These are links
to optional tools with their own license terms.
The contrast guidance follows the WCAG 2.2 text and non-text criteria linked
in the reference. Coriander includes original instructions and links.

Website inspiration references, 29 November 2026. The
[One Page Love gallery and MCP](https://onepagelove.com/mcp),
[Siteinspire](https://www.siteinspire.com/), and
[GOV.UK Design System patterns](https://design-system.service.gov.uk/patterns/)
are linked as living reference collections. GOV.UK pattern guidance is
available under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/),
except where stated. Coriander ships links and original research instructions.

Focused quality and release guidance, 28 November 2026. These MIT-licensed
sources informed the following changes in original wording. No upstream files
or tools were incorporated.

| Upstream snapshot | Elements adapted |
| --- | --- |
| [gstack at `36a8ae0`](https://github.com/garrytan/gstack/tree/36a8ae067ca30f2623d6d6146d390d5190720834) | Ship evidence tied to the candidate, plus rendered design review for meaningful visual changes. |
| [pstack at `b7b93c3`](https://github.com/cursor/plugins/tree/b7b93c36be9bcc36a74db438e0fd385d660bc559/pstack) | Attack the Premise, Blast Radius, Boundary Discipline, project-specific verification, and proving a correction catches the old mistake. |
| [Matt Pocock's skills at `bbadaa6`](https://github.com/mattpocock/skills/tree/bbadaa631c37af594e5a05c9cefacd9956136b18) | Resolve facts from the project, ask about choices that matter, review against the agreed outcome, and check where complexity goes when a helper is removed. |
| [Ponytail at `ebd8654`](https://github.com/DietrichGebert/ponytail/tree/ebd8654c2c627f721eb8f9c0d1bd4090a29f9e10) | Retain sound reuse and focused simplicity review as safeguards are clarified. |
| [Addy Osmani's Agent Skills at `e997ac5`](https://github.com/addyosmani/agent-skills/tree/e997ac5b9a74eab332d5e9793bb38a38c8cfdd74) | Verify usable slices, check trust boundaries, detect weakened checks, and place checks by cost and purpose. |

Packaging references checked 24 November 2026:
[OpenAI plugin packaging](https://developers.openai.com/plugins/build/plugins)
and [local skill discovery](https://learn.chatgpt.com/docs/build-skills).
Installed CLI 0.166.0 exposes plugin add/list and marketplace commands; actual
installation and skill discovery were checked with an isolated temporary Codex
home, without model calls. The CLI's install command is available even though
parts of the packaging guide describe desktop installation. Use the verified
client behavior here; do not infer that other versions support the same commands.

Distribution packaging, 29 November 2026. The
[Claude Code plugin guide](https://code.claude.com/docs/en/plugins/create) and
[marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference)
informed the separate manifest and relative marketplace source. Coriander
generates both marketplace entries from its own plugin metadata.

Host compatibility guidance uses the living [Codex MCP guide](https://learn.chatgpt.com/docs/extend/mcp?surface=cli),
[Claude Code MCP guide](https://code.claude.com/docs/en/mcp), and
[Claude Code project instruction guide](https://code.claude.com/docs/en/memory).

Project notes, 28 November 2026. The living [Obsidian CLI guide](https://obsidian.md/help/cli)
and [Graph View guide](https://obsidian.md/help/plugins/graph) document the optional
commands and note links. The integration uses original workflow instructions and
standard command syntax. It bundles no upstream code or assets.

Review feedback, 29 November 2026. [Superpowers Receiving Code Review](https://github.com/obra/superpowers/blob/main/skills/receiving-code-review/SKILL.md)
(Git blob `950da7b74bf6dbed6b8726d12ddadd65a9f5fda7`, [MIT](https://github.com/obra/superpowers/blob/main/LICENSE), copyright 2025 Jesse Vincent)
informed checking findings against the current code before acting on them.
Change uses original wording within its existing authorization boundaries.
