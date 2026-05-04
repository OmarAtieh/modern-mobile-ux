# Visual Artifact Quality

Use this reference when the UI task crosses from behavior into finished visual assets: HTML canvases, slide decks, dashboards, visual reports, designed documents, landing pages, or generated previews. This is a companion to the UX references, not a replacement for them.

## Asset over spec

When the user asks for a page, deck, dashboard, or report, ship the artifact itself. Do not return only an outline or a description of what the asset could become.

## Direction first

Before producing the artifact, choose a direction:

- Mood or register: corporate, editorial, technical, playful, premium, minimal, vintage, cinematic.
- Palette: three to five colors, with one hero accent.
- Typography: one display family plus one body family, with optional monospace for code or data.
- Density: one focal idea per screen, slide, or section.

Then build against that direction. Starting to type before choosing the direction is the usual source of generic output.

## Anti-slop checklist

Fix these before declaring the artifact ready:

- Placeholder or lorem ipsum content.
- Centered body text.
- Default emoji used as iconography.
- Drop shadows on every element.
- Same large border radius on every surface.
- Random purple-blue gradients or decorative blobs.
- Auto-generated chart colors with no hierarchy.
- Equal-weight card grids where nothing has priority.
- Stock-like images that do not reveal the real subject.
- Text density too high for mobile reading.

## Layout rules

- Use a 4px or 8px spacing base.
- Use at most five type sizes.
- Keep prose to roughly 60-75 characters per line.
- Prefer asymmetric layouts and clear focal elements over symmetrical rows of cards.
- On mobile, avoid persistent sidebars and dense multi-column tables.
- Use semantic HTML for canvas/web artifacts and CSS Grid/Flexbox for layout control.

## Relationship to app theme

The app shell and the generated artifact are separate unless the user asks to match the shell. A user's request for a modern pink one-pager should produce a modern pink one-pager even if the host app is using a terminal-style theme.

