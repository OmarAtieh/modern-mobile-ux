# Theme Coherence

Use this reference when a product supports multiple visual systems, themes, skins, modes, accents, background styles, or user font-scale preferences.

## Coherence model

Treat each visual system as a product identity, not a palette swap. A serious theme system usually has five axes:

- **Skin / visual system**: the product's distinct surface vocabulary.
- **Mode**: auto, light, dark, or equivalent.
- **Accent**: user-selected or brand-selected emphasis color.
- **Background**: default, animated, solid, image, paper, terminal, or other scene.
- **Text scale**: app preference combined with system accessibility scale.

Every UI primitive should say how it behaves across those axes. If a component only looks right in the default theme, it is not a reusable primitive yet.

## Component rules

- Route surfaces through design-system primitives for cards, dialogs, sheets, menus, text fields, chips, tabs, sliders, checkboxes, radio buttons, snackbars, tooltips, app bars, and bottom navigation.
- Use semantic tokens (`colorScheme.primary`, `surface`, `onSurface`, typography roles, shape roles) instead of hardcoded color, font, shape, or alpha values in feature screens.
- Text and icons should set explicit colors when placed on custom or transparent surfaces.
- Motion belongs to the visual system. If one skin uses ambient motion and another is static, gate the motion explicitly and honor reduced-motion settings.
- Do not infer dark mode locally inside leaf components when the app has a persisted mode preference. Flow the chosen mode or derive from the resolved theme.

## Audit inventory

Maintain a small inventory for large apps:

| Surface | Primitive | Theme status | Gaps |
|---|---|---|---|
| Screen / dialog / sheet | component used | complete / partial / none | migration target |

Update it when adding a new screen or primitive. The inventory prevents a theme system from slowly regressing into "the latest screen is polished, the rest is default."

## Failure patterns

- Palette-only variants where typography, layout density, motion, and chrome still feel identical.
- Hardcoded `Color(...)`, fixed radius, or fixed text size in feature files.
- Dialogs, dropdowns, sheets, and text fields left on library defaults while cards are themed.
- Large text that clips CTA labels or row metadata.
- Animated backgrounds that keep moving when reduced motion is requested.

