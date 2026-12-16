# UI and visual craft

UI work fails fast when you treat it like backend code. Across 73 UI-focused prompts from August to December 2026, my rules focus on real rendered inspection, design-system alignment, and rejecting generic AI templates.

## Reject generic AI-slop UI

Agents default to repetitive card grids, noisy badges, raw tool-log dumps ("Ran this, Ran that, Read this, Read that"), awkward spacing, and mismatched themes. I push back directly when UI feels clunky or generic:

- Preserve the product's existing visual language and design system unless asked to redesign.
- Reuse and compose existing components, viewers, editors, preview endpoints, and thumbnail pipelines instead of creating a parallel rendering path.
- Never ship generic template wrappers when the model or integration can produce native, context-aware visual layouts.
- When displaying activity or status, group steps into clear human-readable summaries instead of dumping raw plumbing labels.
- Make thumbnails and previews semantic (real document content, cover page, live preview, or visual rendering) rather than placeholder file icons.

## Live clickable prototypes over static mockups

For any non-trivial UI proposal:

- Build live, clickable states using the real component library (served on localhost or a preview route such as `/mock/<feature>`).
- Never ask me to approve a design from ASCII art, static frames, or prose descriptions alone.
- Do not remove or replace an existing page, component, flow, or concept without explicit approval; list any such removal separately.

## Full-size browser verification

Code inspection and unit tests never prove visual quality. Before showing me UI work or opening a PR, inspect the real rendered app in Chromium at full size across every relevant combination:

- Light mode and dark mode
- Desktop viewport and phone viewport (390px)
- Key interactive and edge states (empty, loading, error, expanded/collapsed, long labels/overflow, restricted/fallback modes)
- Real keyboard navigation and focus retention (for example pressing Enter on a toggle must not drop focus onto `BODY`)

Never rely on shrunk contact sheets; contact sheets hide truncation, alignment drift, contrast bugs, and mobile overflow.

## Keep UI inside the building lane and `main`

From [AGENTS.md](../AGENTS.md):

- Do not delegate UI design, UI implementation, or visual inspection to `scout`, `reviewer`, or `task` lanes.
- The `expert` lane that builds the UI inspects every state at full size itself.
- `main` performs the required review on UI diffs by viewing the rendered surface before handing it to me.
- Never write unit tests that pin wording, CSS classes, element sizes, or DOM structure. Test real user interactions and contracts; inspect cosmetics visually.

## HTML/SVG diagrams, never Mermaid

For architecture diagrams, flow comparisons, and visual proposals in PR descriptions and design docs:

- Always build clean, legible HTML/SVG diagrams (or rendered PNGs from clean HTML/SVG).
- Never use Mermaid blocks in PR descriptions or proposal docs (`"Always use HTML/SVG diagrams instead of Mermaid. Never Mermaid."`).
- Keep proposal docs visual and light on prose: clear diagrams, compact tables with real numbers, and short direct explanations.
