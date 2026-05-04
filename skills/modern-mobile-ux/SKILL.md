---
name: modern-mobile-ux
description: A standalone Q2 2026 mobile UX playbook for Android / Jetpack Compose. Owns interaction patterns, navigation structure, state surfaces (empty / loading / error / offline / conflict), accessibility, performance perception, adaptive layouts (compact through xl), multimodal input, AI / agent / chat transparency, microcopy, modern Compose patterns, and consistent delivery quality. Use when designing a screen, adding a tab, auditing thumb-friendliness or accessibility, planning multimodal / voice, writing empty / error / loading states, wiring navigation, validating a release UX path, adding diagnostic visibility, or keeping UI work coherent across themes and ships.
---

# modern-mobile-ux

A 2026 mobile UX skill. Encodes the interaction + structural decisions that drive Compose UI work. Standalone — no prerequisites, no companion design system required.

## Purpose & boundary

**This skill owns** the decisions that determine *how a screen behaves*: navigation pattern, sub-tab placement, surface chrome contract, gesture vocabulary, error / empty / loading / offline / conflict states, accessibility behavior, performance-perception tactics, adaptive layout, multimodal input, AI-chat transparency, microcopy. Every recommendation traces to a user-visible upside (thumb reach, perceived speed, recoverability, accessibility, trust), never aesthetics.

**Out of scope (deliberately).** Visual identity decisions — color palette, type scale, motion-spec curves, illustration style, shape materials — belong to a *visual design system* (your house style, brand guide, or a sibling skill). UX (this skill) and visual design compose: this skill says *"the active sub-tab needs a state indicator that telegraphs which destination is selected without a hard color flip"*; a visual design system says *"the indicator is a 12dp pill with brand-primary glow."* They cooperate; neither requires the other.

**Standalone usage.** This skill works on its own. There are no required prerequisite docs. If your team has a separate visual design system, drop it in alongside; this skill stays neutral about which one.

## When to apply

Trigger on any of: "design a new screen / tab / destination", "add a sub-tab", "tabs feel inconsistent", "thumb reach", "thumb friendliness", "accessibility audit", "TalkBack", "200% font scale", "loading state is bad", "skeleton vs spinner", "empty state", "first-run", "voice input", "multimodal", "tablet", "foldable", "list-detail", "predictive back", "tool-call card", "agent transparency", "stream UX", "microcopy", "error message wording", or any UX-related issue.

## Reading order

| Task | Read first | Then |
|---|---|---|
| New top-level destination | `references/navigation.md` · `references/chrome.md` | `references/adaptive_layout.md` |
| New sub-tab | `references/navigation.md` · `references/chrome.md` | `references/decision_log.md` |
| Error / empty / loading | `references/state_surfaces.md` | `references/microcopy.md` |
| Form / text input / voice | `references/forms_input.md` | `references/accessibility.md` |
| Chat / agent / tool-call | `references/ai_chat_ux.md` | `references/state_surfaces.md` |
| Accessibility audit | `references/accessibility.md` | `references/microcopy.md` |
| List / scroll / grid | `references/performance_perception.md` · `references/interaction.md` | `references/state_surfaces.md` |
| App lifecycle / deep link / share | `references/lifecycle_integration.md` | `references/navigation.md` |
| Onboarding / permissions / privacy | `references/onboarding_privacy.md` | `references/microcopy.md` |
| Settings / sync / data portability | `references/settings_data.md` | `references/microcopy.md` |
| Locked decisions on this app | `references/decision_log.md` (always) | the rest |
| Theme / skin / visual-system coherence | `references/theme_coherence.md` | `references/visual_artifact_quality.md` |
| Diagnostics / observability surface | `references/diagnostics_observability.md` | `references/state_surfaces.md` |
| Release validation / handoff | `references/release_validation.md` | `references/workstyle_quality.md` |
| Reviewing UI work quality | `references/workstyle_quality.md` | task-specific UX refs |

## Hard rules

These 12 are non-negotiable. Violations are blockers.

1. **Thumb reach.** Primary or secondary nav sits in the bottom 1/3 on compact-class devices. Top tab bars are forbidden for primary destinations. *Why:* one-handed use is the default posture.
2. **Single source of truth for ambient state.** Active scope (workspace / project / category), agent, model, theme prefs live in exactly one DI singleton or DataStore-backed `StateFlow`. No per-screen copies. *Why:* state drift between two surfaces showing the "same" filter is the most common cross-tab bug class.
3. **Predictive back honored.** Every detail / sheet / nested route uses `PredictiveBackHandler` (or Navigation 3 `NavigationBackHandler`). `BackHandler` that swallows back without an escape path is forbidden.
4. **IME insets consumed.** Every screen with text input applies `Modifier.imePadding()` or `Modifier.windowInsetsPadding(WindowInsets.ime)`. No double-padding from Scaffold + child.
5. **Tappable error states.** Every error has at least one recovery action (Retry · Open fix · Open help · Switch fallback). Static red banner with no CTA forbidden.
6. **No double-Scaffold nesting.** One top-level `Scaffold` per surface; embedded screens expose `*Content()` body composables.
7. **200% font scale floor.** Every screen lays out cleanly at 200% text scale (system × app combined). No clipped text, no truncated CTAs. Test before merge.
8. **Loading budget.** Skeleton placeholder for content > 200 ms; spinner only for opaque progress; never a blank screen for > 100 ms after a user action.
9. **Empty states are designed.** Illustration / large icon + headline + subtext + primary CTA matching the contextual `+`. Bare "No items" forbidden.
10. **Long-press = bulk select. Drag-to-reorder where order matters. Both haptic.** Use `combinedClickable(onLongClick = …)` + `HapticFeedbackConstants`.
11. **Modal vs destination distinction.** Transient flows use `ModalBottomSheet`; persistent surfaces with back-stack / deep-link semantics use route navigation.
12. **Locale + RTL pass.** Verify `LayoutDirection.Rtl` and at least one non-English `Locale.current` (Arabic for RTL, Japanese for character density) before merge.

## Decision trees

**Where does this navigation element go?**
- Top-level destination → bottom nav slot (cap 5).
- Sub-section → sub-tab row above bottom nav (`SecondaryTabRow` + `HorizontalPager`).
- Transient flow → `ModalBottomSheet`.
- List-detail relationship → compact: route nav; medium+: `ListDetailPaneScaffold`.
- Settings / profile → route nav under Settings.

**Skeleton or spinner?**
- < 100 ms → no indicator.
- 100–500 ms → skeleton mirroring final layout.
- 500 ms – 5 s structure-known → skeleton + M3 Expressive `LoadingIndicator`.
- > 5 s OR opaque → determinate progress + cancel.

**Error: where do I show it?**
- User-action error → inline at action site, with retry CTA.
- Background / ambient → persistent banner above content, tappable to fix.
- Catastrophic → full-screen error + Diagnose + Restart.
- Validation → inline under field, on-blur, with `semantics { error(...) }`.

**Sheet, dialog, or destination?**
- One-tap confirmation, no shape state → dialog.
- Multi-field transient flow → `ModalBottomSheet`.
- Has its own back-stack semantics or deep link → route destination.
- Persistent secondary content alongside primary → `BottomSheetScaffold` (peek + expanded).

## Compose with a visual design system — worked illustration

This skill defines **what / when / where**. A visual design system defines **how it looks**. They compose without overlapping.

1. **UX rule (this skill):** "Active sub-tab indicator must telegraph which sub-section is selected without a color switch." → **Visual design (theirs):** shape-morphing pill, rest = outlined, active = filled with ring glow.
2. **UX rule:** "Empty state needs illustration + headline + subtext + CTA." → **Visual design:** illustration uses brand atmospheric palette, headline uses display font, body uses body font.
3. **UX rule:** "Tappable error states need a recovery CTA." → **Visual design:** banner uses your error-tinted surface token; CTA is a Split Button (primary "Retry" + overflow "Diagnose / Switch fallback").
4. **UX rule:** "Tool-call card collapses inline in chat stream." → **Visual design:** rounded-medium card with elevated tonal surface, subtle accent on the running state.

## Reference doc index

- [`references/navigation.md`](references/navigation.md) · [`references/chrome.md`](references/chrome.md) · [`references/interaction.md`](references/interaction.md) · [`references/state_surfaces.md`](references/state_surfaces.md) · [`references/forms_input.md`](references/forms_input.md) · [`references/accessibility.md`](references/accessibility.md) · [`references/ai_chat_ux.md`](references/ai_chat_ux.md) · [`references/adaptive_layout.md`](references/adaptive_layout.md) · [`references/performance_perception.md`](references/performance_perception.md) · [`references/microcopy.md`](references/microcopy.md) · [`references/lifecycle_integration.md`](references/lifecycle_integration.md) · [`references/onboarding_privacy.md`](references/onboarding_privacy.md) · [`references/settings_data.md`](references/settings_data.md) · [`references/decision_log.md`](references/decision_log.md) · [`references/theme_coherence.md`](references/theme_coherence.md) · [`references/diagnostics_observability.md`](references/diagnostics_observability.md) · [`references/release_validation.md`](references/release_validation.md) · [`references/workstyle_quality.md`](references/workstyle_quality.md) · [`references/visual_artifact_quality.md`](references/visual_artifact_quality.md) · [`references/artifact_port_map.md`](references/artifact_port_map.md)

## Examples

- [`examples/example_library_tab.md`](examples/example_library_tab.md) — building a generic Library / Catalog tab with chrome, sub-tabs, empty / loading states, list-detail adaptation.
- [`examples/example_error_recovery.md`](examples/example_error_recovery.md) — turning a silent context-load failure into a tappable, recoverable banner.
- [`examples/example_tool_call_card.md`](examples/example_tool_call_card.md) — inline collapsible agent tool-call card.

## Self-check (the 7 criteria)

This skill is built to satisfy seven properties:

1. **Intelligent design** — overlap is allowed where it aids isolated reading. A reader landing on `state_surfaces.md` finds enough context without flipping back; SKILL.md and refs each repeat the most-load-bearing rules.
2. **Progressive loading** — SKILL.md is ≤ 1500 words and references deeper docs by name only. The agent only loads what the task needs.
3. **≥ 3 generic examples** — `example_library_tab` (structure), `example_error_recovery` (state surface + microcopy), `example_tool_call_card` (AI-native pattern). All scenarios are generic.
4. **Powerful** — every rule cites a user-visible upside; the 12 hard rules are non-negotiable; doctrine isn't softened.
5. **Standalone** — no prerequisites. The skill works without any sibling visual design system; it points to where one would plug in.
6. **Future-repo-ready** — extractable; project-specific decisions sit only in `decision_log.md` as a blank scaffold; everything else is generic.
7. **No internal-data leakage** — a project-name grep returns 0; the skill reads as universal.

## Sources index

Every reference doc cites its sources at the bottom. Q2 2026 currency target: M3 Expressive (May 2025 launch), Compose 1.7 / 1.10, Android 15 / 16, I/O 2025, droidcon 2025, Material 3 site, Android dev docs.
