# Navigation patterns

Owns: bottom nav, sub-tabs, navigation rail / drawer for medium+ classes, `NavigationSuiteScaffold`, breadcrumb, predictive back, deep links. Q2 2026 currency.

## Information architecture — first principles

Before picking a nav pattern, classify each destination:

- **Primary** — top-level pillars of the app, mutually exclusive (Home, Library, Activity, Settings). Cap at 5. Cannot be nested. Always reachable from anywhere in one tap.
- **Secondary** — sub-sections inside one primary (categories, scopes, modes). Cap at 4 visible.
- **Tertiary** — filters, scopes, dimensions on top of secondary. Live in a chip row, dropdown, or sheet.
- **Detail** — drill-down from a list. Always a route, never a sheet.
- **Transient** — single-action / one-off flows (compose, share, picker). Always a sheet or dialog.

Mental model rule: a user should be able to draw the IA on a napkin in 30 seconds.

## Primary destinations — bottom nav

- Material 3 `NavigationBar` with 3–5 destinations max. Compact-class only.
- Each destination: icon + short label. Selected state morphs the icon shape (M3 Expressive shape-morphing). Label visibility follows system pref.
- 5 slots is the upper bound — adding a 6th forces a `…More` drawer; resist. If the IA truly has 6 pillars, one of them isn't a pillar.
- Bottom nav is anchored to system gesture inset; never floats above an inset. Use `NavigationSuiteScaffold` to get the inset wiring for free.

## Secondary destinations — sub-tab row above bottom nav

- When a primary destination hosts secondary tabs, render them in a **`SecondaryTabRow` directly above the bottom nav**, NOT as a top tab bar.
- Wire to `HorizontalPager` so swipe between sub-tabs is gesture-equivalent to tapping. `rememberPagerState()` drives both directions of selection.
- Cap sub-tabs at **4 visible**, more spill into the overflow icon at the right of the row (or scroll if content density justifies).
- Sub-tab row reads from the same scope store that drives any scope/filter selectors so switching scope doesn't drop the user out of the sub-tab they were on.

## Tertiary navigation

- **Filter chips:** horizontal scroll row in chrome Row 2. Multi-select. Persist the selection via DataStore so it survives process death.
- **Scope dropdown:** left of the filter chip row. Single shared component across surfaces.
- **Detail drilldown:** route navigation; never a sheet.

## Adaptive — beyond compact

- Wrap your tabbed surface in `androidx.compose.material3.adaptive.navigationsuite.NavigationSuiteScaffold`. It auto-swaps:
  - Compact → bottom `NavigationBar`
  - Medium → `NavigationRail` (left edge, vertically stacked icons)
  - Expanded / large / xl → `PermanentNavigationDrawer`
- The thumb-friendly bottom-nav contract is preserved on compact; the rail kicks in on tablet/foldable inner-display. This is a cheap one-line wrap.
- See `references/adaptive_layout.md` for class-specific layout choices beyond nav.

## Predictive back gesture (Android 14+)

- Compose ships `PredictiveBackHandler` exposing `Flow<BackEventCompat>` — gesture progress drives custom transitions (sheet collapse, panel slide-out, modal dismiss preview) BEFORE the user commits.
- Compose Multiplatform 1.10.x (2026) deprecates `PredictiveBackHandler` in favor of Navigation 3 `NavigationBackHandler` with split `onBackCancelled` / `onBackCompleted`. **Choose Navigation 3 for new screens** if you've migrated; the deprecation is imminent.
- Innermost handler wins. Handlers must be enable/disable-driven by observable state (don't always-on).
- Wire on every: `ModalBottomSheet`, detail screen, nested-detail screen, profile sheet, picker sheet.

```kotlin
PredictiveBackHandler(enabled = isExpanded) { progress ->
    try {
        progress.collect { event ->
            // event.progress: 0f..1f - drive an animation
            sheetTranslationY.value = event.progress * sheetHeight
        }
        // committed
        dismiss()
    } catch (e: CancellationException) {
        // gesture cancelled - animate back to rest
        sheetTranslationY.animateTo(0f)
    }
}
```

## Drawer patterns

- **Compact:** modal drawer ONLY for ambient settings or a "More" overflow. Never for primary navigation (use bottom nav instead).
- **Medium+:** `DismissibleNavigationDrawer` for surfaces where navigation density justifies it.
- **Expanded+:** `PermanentNavigationDrawer` is acceptable for desktop-class layouts.

## Breadcrumb / back-arrow rules

- **Top-level destinations:** never show a back arrow in chrome Row 1. Bottom-nav handles destination switching.
- **Detail screens:** show back arrow in chrome Row 1 left slot (replaces the empty space; title shifts right).
- **Nested detail (e.g. Run → Step → Tool-call):** show back arrow + truncated breadcrumb (`Run · Step 3 ›`). On compact, breadcrumb shows the immediate parent only; on medium+, full path.

## Deep linking

- Use `androidx.navigation:navigation-compose` deep-link DSL: `composable<Route>(deepLinks = listOf(navDeepLink { uriPattern = "https://app.example.com/item/{id}" }))`.
- **App Links verification (Android 12+):** every domain you advertise must serve `assetlinks.json` at `/.well-known/assetlinks.json` matching your signing-cert SHA-256. Unverified domains fall back to a chooser dialog — bad UX.
- Treat every deep-link as untrusted: validate parameters (numeric IDs are numeric, UUIDs are valid), reject unknown shapes, never auto-execute mutations from a link without explicit user confirmation.
- Provide a fallback path: every deep-link target screen renders a sensible empty / not-found state if the referenced item doesn't exist on this device.

## Modal vs route — the litmus test

A surface needs route navigation if any of:
- It has a shareable URL / deep link.
- It's a back-stack destination users expect to return to with system back.
- It survives process death meaningfully.
- It hosts its own sub-navigation.

Otherwise → sheet or dialog.

## Anti-patterns

1. Top tab bar for primary or secondary navigation. *Always* outdated; fails thumb reach.
2. Bottom nav with 6+ destinations. Spills into "More" with poor recall.
3. Sheet-as-destination (sheets that own their own back-stack semantics or share-link). Use route navigation.
4. `BackHandler { /* swallow */ }` with no escape path. Always offer Cancel / Dismiss / Close.
5. Sub-tab row at the top while bottom nav is at the bottom. Double-thumb-stretch.
6. Navigation rail on compact-class devices (steals horizontal space; invisible on small screens).
7. Per-screen back-arrow handling that ignores predictive back. Wire `PredictiveBackHandler` once at the screen root.
8. Deep links that auto-execute mutations (delete, transfer) — always confirm.
9. Unverified App Links — domain falls back to a chooser, looks broken.

## Sources

- https://developer.android.com/develop/ui/compose/components/navigation-bar
- https://developer.android.com/develop/ui/compose/system/predictive-back
- https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation
- https://developer.android.com/training/app-links/verify-android-applinks
- https://medium.com/@santimattius/goodbye-predictivebackhandler-how-to-migrate-to-the-new-navigation-event-in-compose-6e2f294f5ddb
- https://www.droidcon.com/2025/06/16/mastering-adaptive-uis-in-jetpack-compose-a-dive-into-navigablelistdetailpanescaffold/
