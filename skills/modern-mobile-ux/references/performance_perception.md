# Performance perception — perceived speed beats real speed

Owns: skeleton choice, prefetch, deferred recomposition, `derivedStateOf` rules, image lazy-load, predictive UI loading, scroll smoothness. Q2 2026 currency.

## The core insight

Users don't measure time-to-paint with a stopwatch. They measure "did the app respond?" Within reason, an app that *feels* fast is fast. The tactics below are about responsiveness, not throughput.

## Skeleton placeholders (perceived load)

See `references/state_surfaces.md` for the skeleton rule. Quick version:
- Skeleton mirrors the final layout structure (rows / grid / cards).
- Use `compose-shimmer` (valentinilk) or hand-rolled Modifier.
- Replace skeleton with real content as data lands; cross-fade transition (`AnimatedContent`).

## Predictive / staleness UI loading (Q2 2026)

A pattern emerging in 2025-2026: render last-known content immediately, mark it as stale, refresh in the background.

**Pattern:**
1. On screen open, immediately render data from cache (Room DB / disk).
2. Show a quiet "Refreshing…" pill at the top, dismissible.
3. Kick off the network refresh in a coroutine.
4. When new data arrives, smooth-update the UI; pill dismisses.
5. If refresh fails, pill becomes a tappable "Couldn't refresh — Retry" without overwriting the cached data.

**Apply to:**
- Search result lists (re-rank can be slow; show cached results first).
- Conversation / activity feeds (load last-known list, refresh from DB in background).
- Any read-mostly cached surface.

## Prefetch heuristics

**Recent-item prefetch:** when a list is opened, predict the user will tap one of the top 3. Prefetch their detail content into memory.

**Warm path:** when a chat opens with an agent, ensure the agent's resolver state (capabilities, system prompt, KV cache) is warmed before the user types.

**Image lazy-load with prefetch ahead:** in lists with thumbnails, use Coil 3 `AsyncImage` with `placeholder` + `crossfade(true)`. Compose `LazyColumn` already prefetches ~3 items ahead by default.

**Don't:** prefetch everything. Bandwidth cost and battery drain.

## Compose recomposition discipline

The 2026 perf rules for Compose:

### `derivedStateOf` for boolean derivations

Source state changes rapidly (scroll position, time, token stream). Boolean derived from it changes infrequently. Wrap derivation in `derivedStateOf` to gate recompose:

```kotlin
val showScrollToTop by remember(scrollState) {
    derivedStateOf { scrollState.firstVisibleItemIndex > 5 }
}
```

Without `derivedStateOf`, the parent recomposes every scroll-pixel.

### `@Stable` / `@Immutable` annotations

Mark domain models that don't mutate as `@Immutable` so Compose can skip them in recompose.

```kotlin
@Immutable
data class CatalogRow(
    val id: String,
    val title: String,
    val createdAt: Long,
    val thumbnailUrl: String?,
)
```

Use `kotlinx.collections.immutable` lists (`ImmutableList<T>`) over `List<T>` for parameter skippability.

### Defer state reads via lambdas

Pass `{ scrollState.value }` (lambda) to children instead of `scrollState.value` (read in parent scope). Parent doesn't recompose on every scroll; only the child that invokes the lambda does.

### Compose 1.7+ stability inference

Java collections are now skippable when used immutably (1.7+). Don't always wrap `List<T>` in `ImmutableList`; check inferred stability via `--report` first.

## Image loading

**Coil 3.x** is the standard. `AsyncImage` with `ImageRequest.Builder` + `.crossfade(true)` + `.placeholder(skeleton)` + `.error(placeholder)`. Memory cache + disk cache layered automatically. For large grids (100+ thumbnails), pre-size the image request to avoid loading full-res into memory.

```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(thumbnailUrl)
        .size(Size(360, 360))   // explicit pre-size for grids
        .crossfade(true)
        .build(),
    contentDescription = null,
    modifier = Modifier.size(120.dp),
)
```

## Lazy list keys + animateItemPlacement

```kotlin
LazyColumn {
    items(
        items = rows,
        key = { it.id },  // ← stable keys = correct animations + recomposition
    ) { row ->
        ListItem(
            modifier = Modifier.animateItemPlacement(),
            ...
        )
    }
}
```

Without keys, items recompose on every list change.

## Time-bound recomposition for tickers

Run-elapsed-time tickers ("running for 12s") recompose every second. Read elapsed time via deferred lambda + `derivedStateOf`. Drive the timer via a `LaunchedEffect` with `delay(1000)` in a loop, scoped to the surface that needs it.

## Token-streaming UX (perceived speed)

See `references/ai_chat_ux.md`. Coalesce tokens at ~30 Hz. Don't recompose per token.

## Cold start

- Cold start ≤ 1s on a mid-range device is the modern target. Use `Baseline Profiles` (Android Vitals) to AOT-compile hot paths.
- Avoid heavy `Application.onCreate()` work; defer DB / DI graph build until the first screen needs it.
- Render a splash that's already part of `windowBackground` (not a separate frame) so first paint is the launcher → app handoff.

## Compose Recomposition Highlighter

When debugging perceived speed issues, enable Layout Inspector's recomposition highlight to see which composables are over-recomposing. Common surprises:
- Top-level `Scaffold` recomposing because `Modifier` lambda changes identity each composition.
- `LaunchedEffect(unit)` block where `unit` is a lambda (creates new key each composition).

## Frame timing

- 60 Hz target → 16.67 ms per frame budget. 120 Hz devices → 8.33 ms.
- Use `Modifier.drawWithCache` for expensive draws that don't change between recompositions.
- Move heavy work off the UI thread (`Dispatchers.Default` for CPU, `Dispatchers.IO` for disk / net).

## Anti-patterns

1. Per-token recompose with no coalescing (recomposer saturation).
2. `derivedStateOf` missing on `if (scrollState.value > 100)` — parent recomposes every scroll-pixel.
3. Unkeyed `items(rows)` in LazyColumn — items animate wrong.
4. Loading full-res images into a small thumbnail slot.
5. New lambda passed to child every composition (children always recompose).
6. Prefetching everything; battery / bandwidth cost.
7. Skeleton that doesn't mirror final layout (just a generic shimmer).
8. Heavy work on the UI thread (frame drops, jank).
9. No Baseline Profile (cold start eats AOT-compile cost on every install).

## Sources

- https://developer.android.com/develop/ui/compose/performance
- https://developer.android.com/develop/ui/compose/performance/stability
- https://developer.android.com/develop/ui/compose/performance/bestpractices
- https://github.com/skydoves/compose-performance
- https://coil-kt.github.io/coil/
- https://github.com/valentinilk/compose-shimmer
- https://developer.android.com/topic/performance/baselineprofiles/overview
