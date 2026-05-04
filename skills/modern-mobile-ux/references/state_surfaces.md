# State surfaces — empty / loading / error / offline / pending / conflict / race

Owns: every non-happy-path surface, plus notifications / toasts / snackbars taxonomy. Q2 2026 currency.

## The state matrix

Every list / detail / action surface has 6+ states. Design ALL of them, not just the happy path.

| State | When | Surface |
|---|---|---|
| Loading | Async fetch in flight | Skeleton OR M3E LoadingIndicator |
| Empty | Query returned 0 results | Illustration + headline + subtext + CTA |
| Populated | Happy path | Normal content |
| Error | Fetch / save / sync failed | Inline error with recovery CTA |
| Offline / pending | Network unreachable, action queued | Quiet sync indicator + per-row pending pill |
| Conflict | Two writers raced | "Your version vs latest" picker |
| Race / partial | Some items succeeded, some failed | Per-item status + bulk retry |

## Loading

**Skeleton vs spinner:**

- < 100 ms: render directly. No indicator.
- 100–500 ms: skeleton placeholder mirroring the final layout.
- 500 ms – 5 s, opaque: M3 Expressive `LoadingIndicator` (small, inline).
- > 5 s OR percentage-known: determinate progress bar / ring with cancel.
- > 5 s indeterminate: copy-led ("Still working…") + cancel.

**Library:** `compose-shimmer` (valentinilk) or hand-rolled. Skeleton blocks use a tonal surface tint with a shimmer matching the app's animation budget (subtle drift; static fade if reduced-motion is on).

**Skeleton must mirror the actual layout** — list rows = list-row skeletons, grid cards = card skeletons. Generic full-screen shimmer forbidden.

## Empty states

Every list / tab gets a designed empty-state composition. Bare "No items" forbidden. Structure: illustration / large icon (~96dp) → headline (`titleMedium`) → subtext (`bodyMedium`, alpha) → primary CTA matching the contextual `+` → optional link-style secondary.

Visual treatment delegated to a visual design system (illustration style, colors). Copy ladder in `microcopy.md`.

**Empty-state variants by cause:** no data ever ("Add your first item" CTA) · filtered to zero ("No matches in this scope" + Clear filter) · permissions denied (grant CTA) · offline + cache miss (retry-when-online).

## Error states

**Universal rule:** every error has a recovery action. Static red banners with no CTA forbidden.

### Placement decision

```
Error happened
├─ User-action (Send / Save / Run failed)?
│  └─ Inline at action site (under input / message status pill / above button).
│     MUST include retry CTA. Toast alone is not enough.
├─ Background / ambient (sync failed, model unloaded, context not loaded)?
│  └─ Persistent banner at top of affected surface, tappable to "Open fix".
├─ Catastrophic (DB corrupt, OOM, crash recovery)?
│  └─ Full-screen error + Diagnose CTA + Restart.
└─ Validation (form field, command arg)?
   └─ Inline under field, on-blur. Red ink + supporting text + Aria semantics.
```

### Visuals

- Banner: tonal error surface using `colorScheme.errorContainer`. Never `Color(0xFFB00020)`.
- Icon: `Icons.Outlined.ErrorOutline`, tint `colorScheme.error`.
- Headline: `titleSmall`, color `colorScheme.error`. Lead with user-facing problem, not exception.
- Body: `bodyMedium`, color `onSurface`. One-line plain explanation + what they can do.
- CTA: `TextButton` for primary recovery; overflow for secondary.

### Microcopy ladder (see `microcopy.md`)

1. **What happened** — user terms, no exception class.
2. **Why it matters** — what they can't do (only if non-obvious).
3. **What to do** — single primary verb, one supporting verb max.

Bad: `"Error 502: Upstream timeout exceeded retry budget."`
Good: `"Couldn't reach the model right now. Try again, or switch to a local one."`

## Offline / pending

For network-dependent actions:

- Reachable: action shows "sending → done" with local optimistic state where safe.
- Unreachable: per-row "Queued · tap to retry" pill in `colorScheme.tertiary`.
- Auto-retry on network return (silent if successful).
- Per-row status pill, NOT a global banner.

Sync-state vocab when applicable: Queued → Sending → Synced → Failed. Quiet header indicators, never warning banners.

## Optimistic UI

Local writes (toggle preference, edit label, create tag) write locally and render success immediately; reconcile if a downstream check fails. If the operation is local + write-only, optimistic is safe; if it crosses a network or has server-side validation, show pending → confirmed. Roll-back surfaces as a snackbar with Undo.

## Conflict resolution

Rare, but agent-vs-user can race during background writes. Show a `ModalBottomSheet` with non-technical language: `Keep mine / Use latest / Merge manually / Cancel`. Never "your version" / "their version". For manual merge: side-by-side diff with field-level checkboxes.

## Race / partial-success

When a bulk operation partially succeeds: per-item status next to each row (success ✓ / pending ◌ / failed ✗); bottom action bar with "Retry failed (3)" + "Dismiss". Don't dismiss the surface on partial success — users need to see what didn't work.

## Notifications, toasts, snackbars

| Surface | Use for |
|---|---|
| **System notification** | Async work completing while app is backgrounded |
| **Snackbar** | Action confirmation with optional Undo (3–7s auto-dismiss) |
| **Toast** | Avoid in modern apps — use Snackbar |
| **Inline banner** | Persistent ambient state (offline, error, governance) |
| **Modal dialog** | A decision that must happen now |

**Snackbar rules:** max one at a time; placed above the bottom nav; action right-aligned and single-word ("Undo", "Open"); never use for retry-needed errors (they auto-dismiss).

**Notification channels:** every notification belongs to a user-controllable channel ("Background tasks", "Mentions") with default importance per channel.

## Anti-patterns

1. Spinner where a skeleton would convey structure.
2. Blank screen for > 100 ms after a user action.
3. Empty state of just "No items".
4. Toast for an error that needs retry. Use inline.
5. Error message that exposes exception class names.
6. Validation that fires on every keystroke. Use on-blur.
7. Generic full-screen shimmer that doesn't mirror final layout.
8. Per-screen retry logic; route through a sealed `RecoveryAction` class.
9. Snackbar for critical info (it auto-dismisses; user misses it).
10. Modal "Are you sure?" for non-destructive actions.
11. Notifications without a channel (Android 13+ requirement; users can't mute them).

## Sources

- https://github.com/valentinilk/compose-shimmer
- https://m3.material.io/components/loading-indicator
- https://supercharge.design/blog/material-3-expressive
- https://www.notion.com/blog/how-we-made-notion-available-offline
- https://appmaster.io/blog/offline-first-background-sync-conflict-retries-ux
- https://m3.material.io/components/snackbar/overview
- https://developer.android.com/develop/ui/views/notifications/channels
