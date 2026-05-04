# Example — Recovering from a silent context-load failure

A worked walkthrough applying state-surface + microcopy rules to fix a common bug class: silent ambient errors with no recovery path.

## The bug

User opens a chat. Some background subsystem the agent depends on (a context store, a retrieval index, a cached set of capabilities) fails to load. Conversations work, but the agent has no access to the missing context. No banner, no toast, no indication. User notices "agent feels stupid" but can't tell why. Diagnostics shows `context_load_failed=true` — but the user doesn't know to look there.

Violates SKILL.md hard rule #5: every error must have a recovery action.

## Step 1 — surface placement

Apply `state_surfaces.md` "Error placement decision": background / ambient → persistent banner. Place it **above the chat input** (chrome-anchored banners fight with scroll). Why not toast? Toasts disappear; this state persists. Why not full-screen? Chat works without the missing context — degraded, not broken.

## Step 2 — visual

Surface uses your error-tinted tonal surface (`colorScheme.errorContainer`) + `MaterialTheme.shapes.medium`. Row contents: error icon (tint `colorScheme.error`) → headline (`titleSmall`, `colorScheme.error`) + body (`bodySmall`, `onSurface.copy(alpha=0.78)`) in a weighted Column → `TextButton("Diagnose")` → `IconButton(Close, contentDescription = "Disable for this session")`.

No `Color(0xFF…)`; theme-routed colors only; adapts to dark / light / accent automatically.

## Step 3 — microcopy (apply `microcopy.md` ladder)

1. **What happened:** "Your context didn't load."
2. **Why it matters:** "Suggestions and recall won't work until it does."
3. **What to do:** "Diagnose" (primary) · "Disable for now" (X icon, secondary).

Rejected alternative: `"Context subsystem unavailable. Error code CTX-3."` — exposes internals, no recovery.

## Step 4 — recovery actions

**Primary "Diagnose":** routes to a diagnostics surface (Settings → Diagnostics) where the actual failure is shown — DI race / DB locked / disk full — with a "Retry now" button.

**Secondary "Disable for now":** session-scoped suppression flag. Banner dismisses; chat works degraded. On next launch, banner re-appears if state still failing.

## Step 5 — auto-dismiss when fixed

Wrap the banner in `AnimatedVisibility(visible = state == Failed && !sessionSuppressed)` with `fadeIn + slideInVertically` enter / `fadeOut + slideOutVertically` exit. When the underlying `StateFlow<LoadState>` transitions to `Loaded`, banner crossfades out automatically.

## Step 6 — accessibility (apply `accessibility.md`)

- `Modifier.semantics { liveRegion = LiveRegionMode.Polite }` so TalkBack announces it on appearance.
- Descriptive `contentDescription` on the close icon ("Disable for this session", not just "Close").
- Color-blind safe: error icon + tonal-error color + text — three signals.
- 200% font scale: banner grows vertically; doesn't truncate.
- Reduced motion: enter/exit transition uses `tween(0)` if `ANIMATOR_DURATION_SCALE = 0`.

## Step 7 — diagnostics integration

The diagnostics surface shows: last load attempt timestamp, last error reason, "Retry now" button, working-set stats, doc link to a help article.

A feature that can only be validated by `adb logcat` is not design-complete. The diagnostics route is part of the same change.

## Outcome

**Before:** silent failure; user confused; agent appears stupid.
**After:** banner with three-line microcopy + Diagnose + Disable + auto-dismiss + TalkBack-readable + Diagnostics route.

The skill turned "tappable error states must have recovery" into a complete pattern: visual + microcopy + recovery + a11y + diagnostics integration.

## Generalizing the pattern

This template applies to any **degraded-but-working** ambient failure:

- A retrieval index that didn't rebuild.
- A connectivity-dependent feature that's currently offline.
- A user-configured integration whose credentials expired.
- A model that failed to load and fell back to a smaller one.

Whenever the app continues to function but with reduced capability, surface it. The user is owed an explanation and a recovery path.
