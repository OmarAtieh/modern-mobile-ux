# Example — Inline collapsible agent tool-call card

A worked walkthrough applying modern-mobile-ux to design the inline tool-call card pattern that's become a 2025-2026 AI-chat staple.

## What it is

In-message visual cards showing tool execution as it happens. Replaces buried metadata strings with first-class UI. Adopted by Claude, ChatGPT, Gemini, and most modern agentic chat apps.

## Step 1 — data model

Define an `@Immutable ToolCallCardModel(id, toolName, displayName, args, state, startedAt, finishedAt?, source)` where `state` is sealed `Running | Done(result) | Failed(error)`. If your runtime emits structured tool-call metadata, populate from it directly. If it embeds calls in prose (XML-ish tags, pseudo-JSON), parse once at message boundary — never on every render.

## Step 2 — card states (apply `ai_chat_ux.md`)

| State | Header copy | Visual |
|---|---|---|
| Running | "Searching the web…" | M3 Expressive LoadingIndicator + tonal accent glow |
| Done | "Searched · 3 sources · 412 ms" | Compact summary, expand chevron |
| Failed | "Couldn't reach search API" | Error tint, retry CTA |

Verb-led microcopy — present-progressive while running, past tense + summary when done. See `microcopy.md` "Stream / status microcopy."

## Step 3 — collapse / expand defaults (apply `interaction.md`)

- **Running:** auto-expanded (live status visible).
- **Done:** auto-collapsed (just summary).
- **Failed:** auto-expanded (error visible).

Tap header to toggle. `AnimatedContent` for the transition. Predictive back doesn't apply (inline, not a route).

## Step 4 — expanded contents

Header (collapsible chevron) → query rows (friendly key/value, JSON-pretty if shape is complex) → result preview (first 5–10 lines + "Show more" disclosure) → footer (source · latency).

## Step 5 — visual treatment (delegated)

`Card(containerColor = colorScheme.surfaceContainerHighest, shape = MaterialTheme.shapes.medium, border = BorderStroke(1.dp, colorScheme.outline))`. Brand-specific finish belongs to your visual design system. This skill defines when/structure; visual design defines look.

## Step 6 — placement in chat stream

Cards render **inline between user and assistant turns**, belonging to the assistant's turn — BEFORE the assistant's text bubble. Multiple tool calls stack vertically. Indent slightly (24dp) so they're visually subordinate to bubbles.

## Step 7 — streaming behavior

When model emits a tool call mid-stream:

1. Streaming text pauses at the boundary.
2. Card appears (Running state).
3. Tool executes; card updates header status.
4. On done: card collapses to summary.
5. Streaming text resumes below.

The card's appearance must not jank the scroll position; if the viewport is at the stream tail, auto-follow the new content downward.

## Step 8 — accessibility, recovery, cancellation, citations

- A11y: `role = Role.Button` + `stateDescription = "Expanded" | "Collapsed"`; `liveRegion = LiveRegionMode.Polite` so TalkBack announces "Searching the web"; status icon has explicit `contentDescription`; tap-toggle is keyboard-accessible.
- Failure recovery: `[ Retry ]` re-fires the call; `[ Continue without ]` writes a synthetic result and tells the agent to move on. Hard rule #5 — no failed card without recovery.
- Cancel-mid-tool: small "Stop" button next to the running indicator commits a partial result or cancellation record; agent sees the cancellation in its next step.
- Citations: each result row in the expanded card has a citation chip → preview sheet with "Open source".

## Step 9 — performance (apply `performance_perception.md`)

`@Immutable` on `ToolCallCardModel`; `key = { it.id }` in LazyColumn; coalesce status updates at 30Hz; `derivedStateOf` for `isExpanded` boolean.

## Outcome

A tool-call card pattern that surfaces structured data without new infrastructure, has clear running/done/failed states, verb-led microcopy, sensible collapse defaults, accessible semantics + recoverable failure, mid-tool cancellation, and source citations. Table stakes for any agentic chat app shipping in 2026.
