# Adaptive layout — WindowSizeClass 2, list-detail, foldable, tablet, dark mode, landscape

Owns: how layout adapts across compact / medium / expanded / large / xl, plus dark mode, landscape, density, and motion-as-UX. Q2 2026 currency.

## The 5-class viewport contract

| Class | Width | Typical device | Primary nav |
|---|---|---|---|
| Compact | < 600 dp | Phone portrait | Bottom `NavigationBar` |
| Medium | 600–839 dp | Foldable inner / small tablet portrait | `NavigationRail` (left edge) |
| Expanded | 840–1199 dp | Tablet landscape | `NavigationRail` or `PermanentNavigationDrawer` |
| Large | 1200–1599 dp | Desktop | `PermanentNavigationDrawer` |
| Xl | ≥ 1600 dp | Large desktop | `PermanentNavigationDrawer` + secondary panes |

Detect via:

```kotlin
val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass
val widthClass = windowSizeClass.windowWidthSizeClass
when (widthClass) {
    WindowWidthSizeClass.COMPACT -> CompactLayout()
    WindowWidthSizeClass.MEDIUM -> MediumLayout()
    else -> ExpandedLayout()
}
```

## Spacing, grid, breakpoints

- 4dp grid baseline (everything aligns to 4 / 8 / 12 / 16 / 24 / 32 dp).
- M3 page margins: 16dp compact, 24dp medium, 32dp expanded+.
- Column count: 1 compact, 2–3 medium, 4–6 expanded, 8–12 large/xl. `LazyVerticalStaggeredGrid(GridCells.Adaptive(minSize = 180.dp))` picks columns automatically.
- Touch targets stay 48dp regardless of viewport; content density grows.
- The 600dp boundary is the most-violated edge — test at 599dp and 600dp specifically. Foldable inner displays land at ~600dp portrait. Resize from 320dp to 1600dp as a smoke test before any layout change ships.

## NavigationSuiteScaffold (the cheap win)

Wrapping your tabbed surface in `NavigationSuiteScaffold` auto-handles the bottom-nav → rail → drawer swap. The thumb-friendly bottom nav stays on compact; rail kicks in on medium+ for free. Iterate destinations as `item(selected, onClick, icon, label)` entries.

## ListDetailPaneScaffold (the big win on medium+)

Library (list | detail), Activity (run list | drilldown), any list-detail surface is a candidate.

On compact: list and detail are separate routes (push detail).
On medium+: side-by-side panes via `NavigableListDetailPaneScaffold(navigator, listPane, detailPane)`.

The `Navigable*` variant integrates with predictive back; on compact, swiping back collapses detail to list naturally.

For three-pane work (list / detail / extra), use `SupportingPaneScaffold` (M3 Adaptive 1.1+).

## Foldable posture

`currentWindowAdaptiveInfo()` exposes `windowPosture.isTabletop` (half-folded landscape) / `isBookPosture` (half-folded portrait) / `hingeBounds`. Tabletop: split top (preview) + bottom (controls). Book: two-page spread minding the hinge gutter. Most apps can ship `NavigationSuiteScaffold` + `ListDetailPaneScaffold` first and defer posture-specific layouts until a real ask lands.

## Dark mode

- Follow system theme by default (`isSystemInDarkTheme()`).
- Allow user override (Auto / Light / Dark) in Settings — DataStore-persisted, immediate apply.
- Never assume light mode in a screen — every `Color(0xFF…)` in your code is a dark-mode bug.
- Test images and illustrations against both backgrounds; pure white photos on dark mode glare.

## Landscape

Decide per screen:
- **Allowed and useful** — chat thread, video, map, gallery.
- **Allowed but unchanged** — most settings screens; rotates but stays single-column.
- **Locked portrait** — onboarding flows where landscape would force redesign and the user doesn't gain anything.

`activity.requestedOrientation = ActivityInfo.SCREEN_ORIENTATION_PORTRAIT` only when truly needed. Rotation locks frustrate tablet / fold users.

## Density / display-size pref

A user-controllable display-density setting is a strong accessibility win. Anchor at the platform's default density and offer 0.85 / 1.0 / 1.15 / 1.30 multipliers (or similar). **Independent** of `WindowSizeClass` — scales density, not viewport class. Both work together.

Implementation: override `Configuration.densityDpi` in `attachBaseContext` so it survives configuration changes.

## Motion (UX rationale)

Motion is a UX tool, not decoration. Animate when direction matters (sheet sliding up tells where it came from), continuity matters (thumbnail expanding preserves "this is the same item"), or attention matters (subtle pulse on a new item). Don't animate looping ambient effects (ignored or annoying) or surprise motion the user didn't trigger.

Transition durations 200–300ms feel responsive; > 500ms feels sluggish. Use `MotionScheme` (M3 Expressive) for system-wide curves. Reduced motion (see `accessibility.md`) gates decorative motion but preserves functional motion (predictive back, sheet drag).

## Adaptive rules per surface

| Surface | Compact | Medium+ |
|---|---|---|
| Conversation list | Single column | Two-pane: list \| thread |
| Library / Catalog | StaggeredGrid (1 col) | StaggeredGrid (2–3 cols) |
| List + detail patterns | Pushed route | List-detail right pane |
| Settings | Stacked | Two-pane: section list \| content |
| Chat thread | Full width | Full width OR with canvas-preview right pane |

## Chrome on medium+

The HUD chrome contract (chrome.md) still applies: title row spans the content area (not the rail); scope selector unchanged; sub-tab row stays above the bottom-nav slot (now empty), aligning to the bottom. Alternative: in list-detail surfaces, sub-tabs can move to the top of the right pane (decide per surface; don't auto-swap).

## Resize / rotation

Compose recomposes on configuration change. Use `rememberSaveable` for state that must survive rotation. Animate the nav-suite swap via `NavigationSuiteScaffold`'s built-in transition.

## Edge-to-edge + IME insets

Android 15 enforces edge-to-edge by default — your app extends behind the status bar and gesture nav unless you opt out. UX implications:

- Call `enableEdgeToEdge()` in your activity (or rely on the default).
- Apply system-bar insets to chrome: `Modifier.windowInsetsPadding(WindowInsets.systemBars)` on the top-level Scaffold (built into M3 Scaffold) so content doesn't sit under status bar.
- IME insets MUST be consumed by every text-input surface: `Modifier.imePadding()` or `Modifier.windowInsetsPadding(WindowInsets.ime)`. Hard rule #4. Double-padding from Scaffold + child collapses content awkwardly when keyboard opens.
- For full-bleed media (image preview, video, map), draw under system bars but render system-bar scrims so text remains legible.

## Adaptive testing

Test on Pixel Fold inner (~600dp portrait → medium), Pixel Fold outer (compact), Pixel Tablet (landscape → expanded), and the resizable emulator (drag corners to walk all 5 classes). Add screenshots per class to the validation doc when shipping a layout change.

## Anti-patterns

1. Bottom nav on tablet (steals half the bottom of the screen, far from finger).
2. Single-column list-detail on a tablet (forces awkward back-and-forth).
3. Hardcoding `if (deviceIsTablet)` instead of `WindowSizeClass`.
4. Canvas / preview pane that doesn't respect hinge bounds on a foldable.
5. Layout that breaks at 600dp boundary (the most common actual edge).
6. Forgetting `rememberSaveable` for selection state during rotation.
7. Assuming light mode in any color choice.
8. Forced portrait-lock everywhere (rotates the user against their device).
9. Looping ambient animation that runs forever (battery + attention drain).

## Sources

- https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation
- https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-layouts
- https://android-developers.googleblog.com/2024/09/jetpack-compose-apis-for-building-adaptive-layouts-material-guidance-now-stable.html
- https://www.droidcon.com/2025/06/16/mastering-adaptive-uis-in-jetpack-compose-a-dive-into-navigablelistdetailpanescaffold/
- https://developer.android.com/develop/ui/compose/layouts/adaptive/adaptive-dos-and-donts
- https://m3.material.io/styles/motion/overview
