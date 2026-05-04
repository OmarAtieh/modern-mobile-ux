# Chrome contract — title bar / status / HUD / scope selector

Owns: the canonical header rows every tabbed surface should share. Goal: a single composable (call it `AppTabbedSurface`) that every primary destination wraps in, so chrome behavior is identical across the app.

## The HUD principle

**HUD = title-bar chrome that also carries status info.** ONE row at the top of each surface combining title-bar function (label, breadcrumb, back arrow when nested) with status-bar function (active model badge, active agent badge, context-window % indicator, governance/warning chip). Same format across every surface. NOT a separate floating pill.

The complaint that drives this rule: when each primary destination has a different title-bar pattern, the app feels "all over the place" and users lose orientation. Fix is one composable, identical layout, no per-surface variants.

## Row 1 — title + status

**Layout (left → right):**
1. (Optional) back arrow on detail screens
2. (Optional) brand-aware accent rail (3–4dp vertical, color = `colorScheme.primary`)
3. Tab label — `titleLarge` — primary destination name (e.g. "Library")
4. Spacer (weight 1f)
5. Status badges: active model · active agent · context-% · governance warning chip if active
6. Action icons: Search · Filter · Overflow — **fixed order across all tabs**

**Format rules:**
- Typography: `titleLarge` for label, `labelMedium` for badges, `labelSmall` for context %.
- Inks: `MaterialTheme.colorScheme` only — never `Color(0xFF…)`.
- Action icons set `tint = colorScheme.onSurface` explicitly.

## Row 2 — scope selector (when relevant)

A consistent scope selector across surfaces. Two components, side by side:

- **Left:** scope dropdown — pill button with current scope name + ▾. Tap opens a dropdown with the scope list + "+ New scope" affordance.
- **Right:** filter chip row — horizontal scroll of multi-select scoping chips.

**Surfaces that show this row:** any list-bearing primary destination that needs to be scoped (chat list, library, activity feed).

**Surfaces that do NOT:** Settings, ambient diagnostics, support flows.

**Implementation rule:** extract one shared composable. NO per-surface variants.

**Single global state via DI singleton (e.g. `ScopeStore`):**
- `activeScopeId: StateFlow<String?>` — null = "All"
- `activeFilterChips: StateFlow<Set<String>>`
- Persistence via DataStore (survives process death)

Every scope-aware surface reads/writes this same store. Setting scope on Library → Activity tab opens with the same scope selected.

## Row 3 — sub-tab summary (sub-tab-only, optional)

When a surface hosts sub-tabs and the user is in one, optionally show a subtle Row 3: sub-tab name + count (e.g. "Items · 12 visible"). `bodySmall`, color `onBackground.copy(alpha = 0.65f)`. Skip on dense screens.

## Action-icon ordering (fixed)

| Slot | Icon | Tap |
|---|---|---|
| 1 | Search | Opens in-surface search (sheet or expanded chrome) |
| 2 | Filter | Opens filter sheet (or activates Row 2 filter chip row) |
| 3 | Overflow (`MoreVert`) | Sheet menu with rare actions (export, settings, help) |

Surface-specific actions (e.g. "Stop running work" on an activity feed) live in Row 1's right zone *before* Search, OR in a Split Button below the chrome — never injected into the action-icon row.

## Scroll behavior

The chrome **does not collapse on scroll.** Deliberate departure from `enterAlwaysScrollBehavior`. Rationale: HUD carries persistent status info (model · agent · ctx %) that must remain visible. If vertical-space pressure is real on long lists, address it with skeleton + virtualization (LazyColumn) or compact density mode (Settings toggle).

If the surface genuinely doesn't carry status badges (e.g. a pure read-only profile view), `enterAlwaysScrollBehavior` is fine — but be deliberate about which surface category each destination belongs to.

## Back arrow rules

- Appears only on detail screens (item detail, profile, run detail).
- Never on top-level tab destinations.
- Tap = pop nav back stack (predictive back).

## Status badges (Row 1 right zone)

Order, left → right:
1. **Active model badge** — `labelMedium`, model name truncated to 12 chars + "…". Tap → model picker sheet.
2. **Active agent badge** — agent name + small avatar dot. Tap → agent picker sheet.
3. **Context-% indicator** — small ring or pill `tokensUsed / tokensMax`. Color: green ≤ 60% → amber 60–80% → red > 80%. Tap → context detail panel.
4. **Governance / warning chip** — only visible if a check is failing. Tappable to open the fix path.

Badges with no current value collapse out (no placeholder).

## Density modes

Optional setting — Default / Compact / Comfortable. Affects:
- Chrome row vertical padding (Default 12dp / Compact 8dp / Comfortable 16dp).
- List item height (Default 56dp / Compact 48dp / Comfortable 64dp).
- Body text size multiplier.

When you ship density modes, label them with their use case ("Default", "Compact for dense lists", "Comfortable for accessibility"), not just T-shirt sizes.

## Anti-patterns

1. Per-surface custom title-bar layout. Use the shared `AppTabbedSurface` always.
2. Floating pill above bottom nav for HUD info. (HUD is the title bar.)
3. Scope selector inside Row 1 (squeezes title). Use Row 2.
4. Action icons in different orders across tabs.
5. Status badges with hardcoded colors. Use `colorScheme.tertiary` / `error` / etc.
6. Collapsing chrome on a status-bearing surface.
7. Scope state stored per-screen.

## Sources

- https://m3.material.io/components/top-app-bar/overview
- https://developer.android.com/develop/ui/compose/components/app-bars
- https://m3.material.io/foundations/layout/applying-layout
