# Example — Designing a Library / Catalog tab

A worked walkthrough applying modern-mobile-ux to a generic Library / Catalog / Inventory primary destination. Use this template when you're adding a tab that lists content the user owns and wants to browse, search, and drill into.

## Step 1 — what does the surface need?

Library hosts: Items · Files · Scheduled · Saved searches. Four sub-tabs. Bottom-nav primary destination.

Read `decision_log.md` first → if your team has logged a decision about scope persistence, sub-tab placement, or empty-state framing, follow it. Otherwise apply the SKILL.md hard rules.

## Step 2 — chrome (apply `chrome.md`)

- Row 1: optional brand accent rail + "Library" title + spacer + status badges (model · agent · ctx %) + action icons (Search · Filter · Overflow).
- Row 2: scope dropdown (left) + filter chip row (right) — same shared composable as other scope-aware surfaces.
- Row 3 (optional): "Items · 12 visible" sub-tab summary.

## Step 3 — sub-tab row (apply `navigation.md`)

`SecondaryTabRow` directly above the bottom nav. Wired to `HorizontalPager` so swipe = tap. Tabs: Items · Files · Scheduled · Saved searches. Cap at 4 visible.

## Step 4 — Items content (apply `state_surfaces.md` + `performance_perception.md`)

Layout: `LazyVerticalStaggeredGrid(GridCells.Adaptive(minSize = 180.dp))` for masonry cards. Loading: skeleton cards for the first 200ms, then crossfade. Empty: 96dp illustration → "No items yet." → "Make a doc, deck, or app — they'll show up here." → `[ + Create new ]` (visual treatment delegated). Populated: thumbnails (Coil 3 + crossfade), title, type badge, relative timestamp; long-press → bulk-select.

## Step 5 — FAB, predictive back, adaptive, scope

- FAB contextual per sub-tab ("+ New item" / "+ Add file" / "+ New task" / "+ Save current search"); M3E **FAB Menu** when a sub-action panel fits.
- Tap item → route nav to detail; detail wires `PredictiveBackHandler`.
- Medium+: wrap in `ListDetailPaneScaffold` (list left, detail right).
- Scope persistence: navigating to another primary destination opens with the same scope selected — both surfaces read from one shared scope store (hard rule #2).

## Step 8 — search + filter (apply `forms_input.md`)

Search icon → expands to a `SearchBar` overlay. Search-as-you-type if the index is local (debounced 150ms); submit-search if it crosses the network. Filter icon → opens a sheet with chip multi-select for type, date, tags. Empty results: "No matches for `<query>` in this scope" + "Clear filter" / "Search elsewhere" CTAs.

## Step 9 — accessibility, share, lifecycle

- A11y: TalkBack reads each card as one stop; 200% font scale reflows; reduced-motion gates skeleton shimmer; type badges pair icon + text.
- Share-from: `ShareCompat.IntentBuilder` producing a deep-link URL + thumbnail.
- Dynamic shortcut: last-opened scope, accessible via launcher long-press.
- `rememberSaveable` for scroll position, selected sub-tab, bulk-select set; survives process death.

## Step 10 — validation

Add a Library entry to your release validation doc covering empty / populated / error scenarios. Internal state routes through Settings → Diagnostics, never logcat.

## Outcome

A Library tab that honors thumb reach, shares scope state across tabs, skeletons cold loads, designs empty states, recovers from errors, adapts to medium+ via list-detail, passes 200% font scale, and survives process death — with visual styling left to your visual design system.
