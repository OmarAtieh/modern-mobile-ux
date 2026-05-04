# Accessibility — TalkBack, large text, contrast, reduced motion, switch control, keyboard, internationalization

Owns: a11y behaviors every screen must satisfy, plus internationalization / RTL / locale-aware formatting and hardware-keyboard navigation. Q2 2026 currency.

## The 2026 floor (non-negotiable)

1. **200% font scale** (system × app combined) lays out without truncation.
2. **TalkBack-readable** — every interactive element exposes role, label, state.
3. **Reduced-motion** — animated backgrounds and decorative motion respect `Settings.Global.ANIMATOR_DURATION_SCALE = 0`.
4. **Color-blind safe** — never use color alone to convey state.
5. **Switch control** — every interactive element has `Role` semantics and is reachable via linear scan.
6. **High-contrast** — meet WCAG 2.2 AA (4.5:1 body, 3:1 large) across all theme variants × light / dark.
7. **Hardware keyboard** — every interactive surface usable with Tab + arrow keys + Enter, with a sensible focus order.
8. **Locale + RTL** — every screen renders correctly in `LayoutDirection.Rtl` and at least one CJK locale.

Each is checked in code review; violations are blockers.

## TalkBack — semantics

**Always set `contentDescription` on icon-only IconButtons.**

```kotlin
IconButton(onClick = onSearch) {
    Icon(Icons.Outlined.Search, contentDescription = "Search")  // ← never null on a button
}
```

For decorative-only icons next to a label, `contentDescription = null` and merge semantics on the parent:

```kotlin
Row(modifier = Modifier.semantics(mergeDescendants = true)) {
    Icon(Icons.Outlined.Folder, contentDescription = null)
    Text("Folder")
}
```

**Use `Role` semantics:** `Role.Switch` / `Role.Button` / `Role.RadioButton` / `Role.Tab`. Custom-built switch-likes without `Role.Switch` are unreadable to switch control / TalkBack.

**State announcements:** `Modifier.semantics { stateDescription = if (isExpanded) "Expanded" else "Collapsed" }`.

**Live regions for streaming:** `Modifier.semantics { liveRegion = LiveRegionMode.Polite }`. Don't use `Assertive` for ambient streams (spammy).

**Group small touch targets** with `mergeDescendants = true` — otherwise TalkBack reads each as a separate stop.

**Heading semantics** for screen titles: `Modifier.semantics { heading() }` so TalkBack users can navigate by heading.

## Focus order

By default, focus follows source order. When that's wrong (a chrome action sits visually after content but logically should be focused first), use `Modifier.focusRequester(...)` + explicit `Modifier.focusProperties { next = ... }` to override.

`Modifier.focusGroup()` groups related elements; switch-control linear scan stays inside the group until exited.

## Large text — 200% scale

App pref maxes at ~1.4× typical; system scale up to 200%. Combined: ~1.78×–2.74×.

**Test:** Android Studio's "Display size and font" slider at 200%. Walk every new screen.

**Common failures and fixes:**
- **Truncated CTAs** — never `maxLines = 1` on action buttons. Use `Modifier.heightIn(min = 48.dp)` so button grows vertically.
- **Clipped headlines** — use `LineBreak.Heading` (Compose 1.7+) + `softWrap = true`.
- **Overlapping rows** — use `weight(1f)` + `IntrinsicSize.Min` or wrap in `FlowRow`.
- **Icon size mismatch at large text** — bump icon size when `fontScale > 1.5f`:
  ```kotlin
  val iconSize = if (LocalDensity.current.fontScale > 1.5f) 28.dp else 24.dp
  ```
- **Bottom-nav labels truncated** — reduce label or use icons-only (system pref).

**Validation requirement:** every release ships a 200% text-scale smoke test across all primary destinations.

## Reduced motion

```kotlin
val animatorScale = remember {
    Settings.Global.getFloat(context.contentResolver, Settings.Global.ANIMATOR_DURATION_SCALE, 1f)
}
val reducedMotion = animatorScale == 0f
```

**Apply to:** animated backgrounds (gate drift / pulse / wave; static fallback); page transitions (use `tween(0)`); skeleton shimmer (static skeleton); decorative micro-interactions (skip).

**Don't apply to:** loading indicators, predictive back transitions, tap ripples (already reduced-motion-aware).

## Color-blind safe

Never use color alone. Always pair with shape, icon, or text.
- Online/offline pill — green vs red, AND dot vs hollow icon, AND text.
- Tool-call status — color, AND icon (spinner / check / x), AND text.
- Filter chip selected — accent color, AND filled vs outlined, AND optional checkmark.

Test in Android Studio's color-blindness simulator (Deuteranopia, Protanopia, Tritanopia).

## High-contrast / WCAG

WCAG 2.2 AA: 4.5:1 body, 3:1 large + UI, 7:1 AAA where feasible.

Check across all theme variants (light + dark, all accents). Tools: Material Theme Builder contrast checker.

## Switch control

Every interactive element is focusable (`clickable` defaults to focusable), has a `Role`, has `contentDescription` or accessible label, and a sensible focus order (use `Modifier.focusGroup()` to group). Test linear scan via Settings → Accessibility → Switch Access.

Group scan: list rows with multiple actions should let users hop into the group, then linearly scan within. Dwell-tap users (hover-to-click) need ≥ 3s before any auto-dismissal and no sub-second precision requirements.

## Keyboard navigation (hardware keyboards)

Foldables, tablets, and Chromebooks ship with hardware keyboards. Every screen should support:

- Tab / Shift-Tab to advance / retreat focus through interactive elements.
- Arrow keys to navigate within lists and grids.
- Enter / Space to activate the focused element.
- Esc to dismiss sheets and dialogs.
- Custom shortcuts via `Modifier.onKeyEvent { ... }` for power users (e.g. ⌘K to open search).

Compose's default focus handling covers most of this; `Modifier.focusRequester(...)` for surface entry points.

## Internationalization + RTL

- **Externalize all strings** to `strings.xml`. Never hardcode user-facing text.
- **Pluralization:** `pluralResource(R.plurals.x_items, count, count)` — different rules per locale (Arabic has 6 plural forms, Russian has 4).
- **String formatting:** use `stringResource(R.string.x, arg1, arg2)`; never concatenate. Word order varies (Japanese subject-object-verb).
- **Locale-aware dates / times / numbers:** `DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM)` + `Locale.current`. Never `"$year-$month-$day"` (US-centric).
- **Currency:** `NumberFormat.getCurrencyInstance(locale)`.
- **Test in:** at least one RTL locale (Arabic or Hebrew) and one CJK locale (Japanese or Chinese) before shipping.

**RTL specifics:** use `start`/`end` padding (flips correctly); `left`/`right` does NOT. Icon directions implying motion (back arrow, next chevron) flip via `Modifier.scale(scaleX = -1f, scaleY = 1f)` when `LocalLayoutDirection.current == Rtl` — or use Material's `AutoMirrored` variants. Test by enabling "Force RTL" in Developer Options.

## Anti-patterns

1. Icon-only IconButton with `contentDescription = null`.
2. Custom Switch without `Role.Switch` semantics.
3. Hardcoded `14.sp` that doesn't scale with `fontScale`.
4. `maxLines = 1` on a CTA / button.
5. `Color.Red` for error with no icon / text.
6. Animated background drifting when reduced-motion is on.
7. Streaming content without `liveRegion = LiveRegionMode.Polite`.
8. Full-screen modal that traps focus without a labeled close button.
9. Hardcoded English strings ("Loading…").
10. `LocalDate.toString()` rendering ISO-8601 to a French user.
11. `start`/`end` padding using `left`/`right` (breaks RTL).
12. Auto-dismissing snackbar with critical info (dwell-tap users miss it).

## Sources

- https://developer.android.com/develop/ui/compose/accessibility
- https://developer.android.com/develop/ui/compose/accessibility/api-defaults
- https://www.w3.org/WAI/WCAG22/quickref/
- https://eevis.codes/blog/2022-12-12/android-animations-and-reduced-motion/
- https://developer.android.com/guide/topics/resources/string-resource#Plurals
- https://developer.android.com/training/keyboard-input/navigation
- https://developer.android.com/guide/topics/ui/accessibility/switch-access
