# Microcopy — voice, error messages, button verbs, progressive disclosure, contextual help, versioning UX

Owns: writing voice for every string the user reads. Q2 2026 currency.

## Voice

**Friendly, clear, brief.** Not corporate. Not cute. Not technical-by-default.

| Bad | Good |
|---|---|
| "Memory subsystem unavailable." | "Couldn't load your context yet — Diagnose →" |
| "Are you sure you want to delete this? This action cannot be undone." | "Delete this? You can't get it back." |
| "Operation completed successfully." | "Done." |
| "Please enter a valid email address." | "Email looks wrong" |
| "Sorry, something went wrong." | "Couldn't reach the server. Try again, or use a local fallback." |

## Friendly-first labels

User-facing terms are friendly; developer detail is one tap deep. Pick the friendly term for *labels*, surface the developer term in *details* (tooltips, settings, logs).

| Friendly | Developer |
|---|---|
| Creations | Artifacts |
| Activity | Observability |
| Health | Diagnostics |
| Workspace | Project (legacy term) |
| Files | Attachments |
| Run | Agent execution session |

If a developer term has no friendly equivalent (e.g. "Tool call", "API key"), keep the developer term — don't invent. Inventing pseudo-friendly terms ("Magic key" for API key) is worse than the technical truth.

## Button verb choice

| Verb | When |
|---|---|
| **Save** | Persist a change to existing thing |
| **Done** | Close a sheet where edits auto-save |
| **Send** | Submit a chat message |
| **Create** | Make a new thing |
| **Delete** | Remove permanently (gated by confirmation) |
| **Archive** | Soft-remove (recoverable) |
| **Discard** | Throw away unsaved changes |
| **Cancel** | Back out of an action |
| **Retry** | Try a failed action again |
| **Open** | Navigate to a related surface |
| **Diagnose** | Open a diagnostic / fix path |
| **Got it** | Dismiss an info banner |

Don't mix Save and Done in same dialog. Don't use "OK" / "Submit" — vague.

## Error message ladder

Three lines, in order:

1. **What happened** — user terms, no exception class.
2. **Why it matters** — what the user can't do (only if non-obvious).
3. **What to do** — single primary verb, one supporting verb max.

```
Your context didn't load.
You won't see suggestions until it does.
[Diagnose] [Disable for now]
```

```
This file is too big.
Limit is 25 MB; this is 41 MB.
[Choose another] [Cancel]
```

## Empty-state copy ladder

```
No items yet.
Make a doc, deck, or app — it'll show up here.
[ + Create new ]
```

```
No agents in this scope.
Pick one from your library or create a custom agent.
[ Browse library ] [ + New agent ]
```

## Progressive disclosure (one-shot inline help)

Replace upfront tutorials with contextual hints surfaced when the user encounters a feature for the first time.

```
ℹ Library is where your saved items live.
  Tap + to make something.
                                       [ Got it ]
```

- Dismissible with persistent dismiss state.
- Shows once per top-level destination on first visit.
- Don't ship more than one at a time.

**Skip:** coachmark libraries that overlay 5 arrows on first launch, multi-step onboarding tutorials, hover tooltips (touch UI), forced full-screen modals for trivial choices.

## Contextual help

- **Tooltips:** for terse labels where developer term is exposed (e.g. "API key" — tooltip explains). Material 3 `PlainTooltip` / `RichTooltip`.
- **Learn-more links:** in settings + onboarding screens, link to a help article. Render as small "Learn more" text link, not a giant CTA.
- **First-run hints:** see progressive disclosure above. One per surface, dismissible, persistent dismiss state.
- **When to dismiss:** auto-dismiss informational tooltips after 3s of inactivity; persistent banners stay until explicitly dismissed; first-run hints stay until "Got it".

## Confirmation dialog copy

For destructive actions:

```
Delete 12 conversations?

You can't get them back. Pinned messages
inside will also be lost.

[ Delete ] [ Cancel ]
```

- Title is the question.
- Body is the consequences (specific about quantity / scope).
- Action verb tinted `colorScheme.error`.
- Cancel is safe path; left position; default focus.

**Confirmation gating rule:** confirm for destructive bulk ≥ 10, last-copy of recoverable item, irrevocable mutation, or revoke-credential. Don't confirm for trivial undo-able actions.

## Stream / status microcopy

For tool-call cards: verb-led, present-progressive while running, past tense + summary when done.

| State | Copy |
|---|---|
| Searching | "Searching the web…" |
| Reading | "Reading 3 sources…" |
| Generating | "Drafting the deck…" |
| Done | "Done · 3 sources · 412 ms" |
| Error | "Couldn't reach search API · Retry" |

## Versioning UX

- **Change indicators:** small "Updated" badge on settings rows whose semantics changed; clears after first interaction.
- **What's new:** once-per-version sheet on app open, dismissible, 3–5 highlights. Skip minor patches.
- **Breaking-change explanations:** if a stored preference's default changes, surface a one-time inline banner ("We changed how X works"); never silently flip user-set values.
- Force-update prompts must be dismissible.

## Locale + i18n

- Externalize all strings to `strings.xml`. Never hardcode user-facing text in Kotlin.
- Use `pluralResource(...)` for plurals — locales have different rules.
- Use `stringResource` with format args, not concatenation. Word order varies.
- Test in at least one RTL locale (Arabic) and one CJK locale (Japanese) before shipping.

## Anti-patterns

1. "Please enter a valid X." — drop "please".
2. Exception-class strings ("NullPointerException", "Error 502").
3. "Submit" / "OK" buttons.
4. Cute error ("Oops! Something went sideways!").
5. Mixed Save / Done in same surface.
6. "Are you sure?" for non-destructive actions.
7. Multi-paragraph error bodies.
8. Hardcoded English strings.
9. First-run tutorial that overlays 5 arrows on the first screen.
10. "What's new" sheet on every patch release (becomes noise).
11. Inventing pseudo-friendly term where developer term is fine.

## Sources

- https://www.ericwongcontentstrategist.com/post/the-definitive-guide-to-ux-writing-2026-how-ai-is-changing-microcopy-forever
- https://blog.logrocket.com/ux-design/progressive-disclosure-ux-types-use-cases/
- https://material.io/design/communication/writing.html
- https://uxwritinghub.com/error-messages-design/
