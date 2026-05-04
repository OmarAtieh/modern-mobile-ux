# Interaction patterns

Owns: long-press, swipe-to-action, drag-to-reorder, pull-to-refresh, edge swipe, gesture vocabulary, haptics taxonomy, touch targets, scrolling behavior, bottom-sheet behavior, app shortcuts. Q2 2026 currency.

## Gesture vocabulary

| Gesture | Meaning | Compose API |
|---|---|---|
| Tap | Primary action | `Modifier.clickable` |
| Long-press | Bulk-select on lists; context menu on items | `Modifier.combinedClickable(onLongClick = …)` |
| Swipe right→left on row | Archive / pin (destructive-light) | `SwipeToDismissBox` |
| Swipe left→right on row | Reveal contextual action sheet | `SwipeToDismissBox` |
| Two-finger swipe up | Pull-to-refresh equivalent for accessibility-mode users | TalkBack scroll-up gesture |
| Pull down on scrollable | Pull-to-refresh | `PullToRefreshBox` |
| Long-press + drag | Reorder list item | `Modifier.detectDragGesturesAfterLongPress` + reorder lib |
| Edge swipe from L | Predictive back | `PredictiveBackHandler` |
| Pinch | Zoom (canvas / image preview only) | `Modifier.pointerInput(detectTransformGestures)` |
| Rotate | Rotate (image / map only) | `Modifier.pointerInput(detectTransformGestures)` |

Don't invent new gestures for standard actions — custom gestures fail accessibility and surprise users.

## Touch targets

48dp minimum every interactive element. `Modifier.minimumInteractiveComponentSize()` wraps small icons in invisible 48dp hit areas. Hit-area expansion: keep visual 24dp, expand pointer via `Modifier.padding(12.dp).clickable { ... }`. Adjacent tappable elements need ≥ 8dp gap so users don't double-fire.

## Long-press = bulk select on lists

**Rule:** any list with > 1 item supports long-press to enter bulk-select mode. Selection state shows in chrome Row 1 ("N selected" + close button). Bulk action bar appears at the bottom (above bottom nav) with destructive actions gated by an explicit confirmation dialog (≥ 10 items, or any unrecoverable single).

Use `combinedClickable(onClick, onLongClick)`; fire `HapticFeedbackConstants.GESTURE_START` on entry. Container color = `colorScheme.primaryContainer` when selected, else `Transparent`.

Exit selection mode via close button, predictive back, or successful bulk action.

## Swipe-to-dismiss / swipe-to-action

Use `SwipeToDismissBox` on list rows.

- Right→left: archive (lightest), pin (medium), delete (destructive — gated by confirmation).
- Left→right: reveal a contextual action sheet (rename, share, tag).
- Color background reveal as the user swipes — `colorScheme.errorContainer` for destructive, `colorScheme.tertiaryContainer` for archive.
- Haptic at threshold cross: `SEGMENT_TICK` lightly; `CONFIRM` if released past threshold.
- Confirmation rule: any deletion of ≥ 10 items, or any single-item that's hard-to-recover (last copy, no archive), routes through an explicit confirmation dialog.

## Drag-to-reorder

Where order matters (favorites grid, ranking list) use long-press-then-drag with a stable reorderable lib (`compose reorderable`) or `detectDragGesturesAfterLongPress` + LazyColumn instance keys. Haptic on entry: `DRAG_START`. On drop: `CONFIRM`. Lifted item gets `elevation.level3` shadow + 1.04× scale; other rows shift via `Modifier.animateItemPlacement()`.

## Pull-to-refresh

`PullToRefreshBox` with M3 Expressive `LoadingIndicator`. Surfaces: any cache-backed list where stale-but-shown is the model. Trigger threshold ~80dp drag. Don't use on streaming surfaces. On error, keep indicator with inline "Couldn't refresh — Retry".

## Edge swipe (predictive back)

See `references/navigation.md`. Use `PredictiveBackHandler` to drive transition progress with `event.progress`.

## Scrolling behavior

- Rely on Compose's built-in scroll physics; don't override fling decay without reason.
- Paged content uses `rememberSnapFlingBehavior(lazyListState)`.
- Sticky elements: `LazyColumn { stickyHeader { ... } }` over manual offset math.
- FAB-on-scroll: extended FAB (icon + label) collapses to icon-only on downward scroll via `LazyListState.firstVisibleItemScrollOffset` + `derivedStateOf`.
- Scroll-to-top: lists > 5 viewports surface a "↑ Top" jump button or auto-scroll-to-top on tab re-tap.
- Default over-scroll glow stays unless replaced.

## Pagination / infinite scroll

For lists > 50 items, use Paging 3 (`androidx.paging:paging-compose`) — never `LazyColumn { items(allRows) }` with 10k entries. Infinite scroll is the modern default with a `LoadingIndicator` row at the tail. Page-end footer "End of results · Refresh" is tappable. For very long chronological feeds, provide a date / scope jump-to. Numbered pagination is rarely useful on mobile.

## Bottom-sheet behavior

- `ModalBottomSheet` for transient flows; tap-outside, drag-down, and back-press all dismiss.
- `BottomSheetScaffold` for persistent peek + expanded (map place picker, audio player mini bar).
- Peek state shows the most-likely-needed action above the fold.
- Focus trap: with a text field inside, focus stays inside; predictive back collapses, doesn't escape.
- Always render the drag handle dash; sheets without it don't look draggable.

## App shortcuts

Static shortcuts (manifest XML): top 3–4 entry points, accessed via long-press launcher icon. Dynamic shortcuts via `ShortcutManagerCompat.pushDynamicShortcut()` for the user's last-used scopes/conversations. Pinned shortcuts via `requestPinShortcut()` for users who want a specific scope on their home screen.

## Quick actions / contextual menus

When a list row has more than 2 actions, surface them via long-press → `Popup` menu OR via swipe → action sheet. Don't put a tertiary `MoreVert` on every row — pollutes the visual rhythm.

## Haptics taxonomy

Use Android 14+ `HapticFeedbackConstants` via a single haptics resolver (no parallel implementations).

| Constant | Meaning | When to fire |
|---|---|---|
| `CONFIRM` | "Yes, that worked" | Send · Save · drag-drop success · select-add |
| `REJECT` | "Blocked / failed / undone" | Validation error · destructive cancel · forbidden action |
| `GESTURE_START` | "Starting a gesture" | Long-press into bulk-select · drag-pickup |
| `GESTURE_END` | "Gesture committed" | Swipe-to-dismiss commit |
| `TOGGLE_ON` / `TOGGLE_OFF` | Switch / chip state change | Filter chip · toggle row |
| `SEGMENT_TICK` | Discrete value step | Slider · segmented-control · swipe-threshold cross |
| `DRAG_START` | Drag-mode entered | Reorder pickup |

Wire to `View.performHapticFeedback(constant)` — does NOT require VIBRATE permission. Respects system "Touch & hold delay / Vibration & haptics" preferences automatically. Resolve via `LocalView.current`; pass through `CompositionLocal` for deep tree use.

**Accessibility implication:** users with motor impairment may have haptics disabled or amplified. Don't make a haptic the *only* feedback channel — always pair with visual.

## Anti-patterns

1. Long-press for primary action (single-tap should work; long-press is reserve channel).
2. Swipe-to-delete with no confirmation when items are unrecoverable.
3. Pull-to-refresh on a streaming chat thread (pull triggers nothing useful).
4. Custom haptics via `Vibrator` with arbitrary patterns. Use `HapticFeedbackConstants` only.
5. Drag-to-reorder without `animateItemPlacement()` — items snap, look broken.
6. Gesture handlers without haptic feedback on commit.
7. Touch targets smaller than 48dp without hit-area expansion.
8. Sheet without drag handle (looks immovable).
9. Custom gesture for an action the platform already has.

## Sources

- https://developer.android.com/develop/ui/views/haptics/haptic-feedback
- https://developer.android.com/references/android/view/HapticFeedbackConstants
- https://developer.android.com/develop/ui/compose/touch-input/pointer-input/drag-swipe-fling
- https://composables.com/material3/swipetodismissbox
- https://developer.android.com/develop/ui/compose/components/bottom-sheets
- https://developer.android.com/develop/ui/views/launch/shortcuts
