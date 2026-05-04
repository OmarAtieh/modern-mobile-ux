# App lifecycle, deep linking, sharing, system integration

Owns: cold/warm/background/restore lifecycle, process death recovery, deep link handling, share-to / share-from / MIME, system app shortcuts, contextual action menus. Q2 2026 currency.

## App lifecycle states (UX implications)

| State | Trigger | UX expectation |
|---|---|---|
| Cold start | Launcher tap, killed process | First paint ≤ 1s on mid-tier; show splash that's part of `windowBackground`; restore last destination if recent. |
| Warm start | App in recents, brought to foreground | Resume on the surface user left; preserve scroll, selection, partial drafts. |
| Hot resume | App still in memory, just backgrounded briefly | Effectively instant. No reload of cached data. |
| Background | User backgrounded the app | Pause animations, halt non-essential streams, but keep persistent connections (e.g. chat stream) alive briefly via `lifecycleScope`. |
| Process death | OS reclaimed memory (low RAM, > 20 min idle) | `SavedStateHandle` restores ViewModel state; `rememberSaveable` restores UI state; user sees their last screen, not the launcher. |

## Process death recovery

Android can kill a backgrounded process at any time. The user should land back where they were — not at the splash.

**Survives:** `rememberSaveable`, `SavedStateHandle`, DataStore/Room/SharedPreferences. **Does NOT survive:** plain `remember`, `viewModelScope` jobs, in-memory caches.

**Rule:** any state the user can't easily reproduce (partial form, scroll position, mid-conversation draft) MUST use `rememberSaveable` or `SavedStateHandle`. Every screen passes a process-death-restore test before merge: open, scroll, draft → `adb shell am force-stop <pkg>` → re-open → verify scroll + draft preserved.

## Deep linking (UX angle)

See `references/navigation.md` for the routing mechanics. UX rules:

- **Cold-start deep link:** when user taps a notification or app-link from another app, skip the splash; jump straight to the target screen with the data it needs.
- **Warm deep link:** if app is already running, navigate inside the existing back stack (don't open a duplicate detail screen).
- **Missing target:** if the deep-link points at a deleted item, render a "Not found — Open Library" empty state, never a crash.
- **Confirmation for mutations:** never auto-execute a destructive action from a deep link without explicit user confirmation in the app.

## Sharing

**Share-to (incoming, `ACTION_SEND`):** declare intent filters narrowly (only MIME types you handle); show a target-picker inside your app; validate payload (size, type, encoding); render as a draft, never auto-sent. Broad `*/*` filters clutter every other app's share sheet.

**Share-from (outgoing):** use `ShareCompat.IntentBuilder(context)` (Android 14+ adds preview thumbnails); custom chooser titles only when they add clarity; include all components for multi-modal payloads (the receiver picks what it wants); don't intercept the share sheet with a custom UI. Don't share data the user hasn't seen (debug strings, raw JSON) — share-as-rendered.

## System app shortcuts

Static shortcuts (XML manifest) for top 3–4 entry points; dynamic via `ShortcutManagerCompat.pushDynamicShortcut` for last-used scopes; pinned via `requestPinShortcut`. Each shortcut needs `shortLabel` (≤ 10), `longLabel` (≤ 25), deep-link `Intent`, monochrome adaptive `Icon` (Android 13+), and categories for assistant integration.

## Quick actions / contextual menus

When a list item supports > 2 actions, surface via long-press → `Popup` anchored to the item, ≤ 6 entries (more = sheet). Each row: icon + label + (optional) shortcut hint. Destructive actions at bottom, separator above. Tap-outside or predictive back dismisses.

## Notifications integration

System notifications: every one belongs to a user-controllable channel (Android 13+ requirement); channel names user-friendly ("Mentions", "Background tasks"); tapping deep-links to the relevant screen, not the launcher; action-button verbs follow `microcopy.md`. Long-running work uses a foreground service with persistent notification — gives the user a "Stop" affordance.

## Background work UX

Use `WorkManager` for deferrable work; respect Doze + battery saver. Surface ongoing background tasks in an in-app activity feed showing next-run time + last-run result. Allow cancellation of any user-initiated background task from that feed.

## Process restart edge cases

- Configuration change (rotation, dark mode, font scale): Compose handles via `rememberSaveable` / `ViewModel`.
- System restart (locale, security policy): `Application.onCreate()` runs again — design DI / cache idempotent.
- User-forced quit: treat as fresh install for in-memory state; persistent state remains.

## Anti-patterns

1. Splash screen as a separate frame — Android 12+ has a system splash API; don't fight it.
2. Cold start that re-fetches the entire app state from network before rendering anything.
3. `remember { ... }` for state the user can't easily re-create after process death.
4. Deep links that auto-execute destructive actions.
5. Broad `*/*` MIME filters that pollute every other app's share sheet.
6. Notifications without a channel.
7. Tapping a notification opens the launcher / home screen, not the relevant content.
8. No process-death-restore test — your app silently loses user state on every memory pressure event.

## Sources

- https://developer.android.com/topic/libraries/architecture/saving-states
- https://developer.android.com/develop/ui/compose/state-saving
- https://developer.android.com/training/sharing/send
- https://developer.android.com/develop/ui/views/launch/shortcuts
- https://developer.android.com/develop/ui/views/notifications
- https://developer.android.com/topic/performance/baselineprofiles/overview
