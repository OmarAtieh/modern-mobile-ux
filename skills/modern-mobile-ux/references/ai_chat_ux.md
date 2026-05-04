# AI / chat / agent UX

Owns: message bubbles, streaming-token UX, tool-call cards, agent transparency, conversation switcher, multimodal in chat, citations, edit/diff suggestions, voice agent, vision input, long-document, cancel-mid-stream, cost/latency disclosure, multi-agent handoff, context-budget visualization, memory transparency. Q2 2026 currency synthesizing Claude (Anthropic), ChatGPT, Gemini, and Pi.

## Message bubble structure

```
[ Avatar ] Sender name · timestamp · model (assistant only)
           ┌─────────────────────────────────────┐
           │ Content (markdown, code blocks,     │
           │   inline tool-call cards)           │
           └─────────────────────────────────────┘
           [Status pill] [tool footnote · tokens · model]
```

- User: right-aligned (LTR), accent-tinted background.
- Assistant: left-aligned (LTR), neutral surface.
- Sender name + timestamp above bubble.
- Footer below bubble carries metadata (model used, token cost, tool count).

## Streaming-token UX

- Coalesce tokens at ~30 Hz cap (`streamingFlow.conflate().sample(33.ms)`); per-token recompose saturates the recomposer.
- Block-level rendering for code / markdown: buffer until closing `` ``` ``, then render — don't reflow partial code blocks.
- Tool-call cards pause the stream, render inline, then streaming resumes below.
- Subtle blinking caret at the line tail communicates "still working" (honors reduced-motion).
- Every streaming response surfaces a "Stop" button. Stopping commits partial output as a final message — no half-rendered state in history.

## Inline tool-call cards

The headline AI-native pattern. Replaces buried tool-execution metadata with visible, collapsible cards.

| State | Visual | Behavior |
|---|---|---|
| Running | Card + LoadingIndicator + accent glow | Auto-expand, live status text |
| Done (success) | Collapsed, header summarizes ("Searched · 3 sources") | Tap to expand: query, args, result snippet |
| Done (error) | Error tint, header shows what failed | Tap to expand: detail + retry CTA |

Expanded contents: tool name + icon, friendly key/value args, result preview (5–10 lines + "Show more"), footer with latency + source. If your runtime emits structured tool-call metadata, render as cards directly — don't re-parse from prose.

## Citations · diff-suggest · live preview

**Citations:** every claim derived from a retrieved source carries an inline citation chip — `[1]` or a small source icon — that expands into a preview sheet (title, snippet, link, retrieval timestamp, "Open source" CTA). Without citations, agents look like they're making things up.

**Edit / diff-suggest:** when an agent edits a doc or file, render the change as a diff (tonal red/green for color-blind safety). User can Accept (applies), Reject (reverts), or Edit further (opens a follow-up turn with the diff as context). Never silently apply — diff is the explicit handoff between agent intent and user authority.

**Live preview pane:** when an agent generates an artifact, show a live preview that updates as it works. Compact: full-screen takeover, predictive back swaps to chat. Medium+: `ListDetailPaneScaffold` with chat left, preview right. Updates incrementally; read-only during generation; user interrupts via "Stop".

## Long-document UX

For agent outputs > 1 screen: render in a scroll container with a sticky table-of-contents rail (right pane on medium+, pull-out drawer on compact); anchor links scroll to heading; bottom action bar: Copy · Export · Continue this thread.

## Predefined follow-up answer chips

After an assistant response with an ambiguous next step, render 2–4 tappable suggestion chips above the prompt bar (`[ Show me an example ] [ Make it shorter ] [ Try another angle ]`). Source: a `suggested_followups` field extracted from model output or pre-set by skill metadata. Tapping fills the prompt and sends.

## Conversation switcher + agent identity

Conversation list is the primary surface; switcher is a single sheet from there with conversations grouped by scope, search bar, swipe to pin/archive/delete, new-conversation button. For active scope-switching, use the chrome scope selector (see `chrome.md`).

**Agent identity:** display name + avatar dot on every assistant bubble; on handoff, render "→ Now with Agent X" separator; tap agent name → profile sheet.

**Multi-agent handoff:** render a handoff card in the stream ("Handing off to <B>: <reason>"). Both agents' identities visible; parent's accent color carried into the sub-agent's response. User can intervene pre-run when latency permits.

## Voice agent + vision input

**Continuous voice mode:** full-screen composable with animated waveform; VAD commits on pause; visible "Stop" at thumb position; falls back to push-to-talk on unstable network; disclose battery cost on entry. **Vision input:** while processing, show "Reading image…" pill below the user bubble; on completion, agent's first turn references what it saw; image stays clickable for re-preview.

## Context budget visualization

LLM context windows are finite. Surface this transparently:

- Chrome Row 1 right zone: small ring or pill showing `tokensUsed / tokensMax`. Color: green ≤ 60% → amber 60–80% → red > 80%.
- Tap → context detail panel showing: each contributing block (system prompt, recent messages, retrieved memory, tool definitions) with token count.
- Approaching cap → soft banner above input: "Context is 85% full. Older messages will be summarized."

## Memory transparency

If the agent has long-term memory: a dedicated surface lists what's remembered, with source/timestamp + edit/delete per memory; privacy disclosure path from settings; memory writes are visible via small "Saved a memory: <title>" toast on creation.

## Cost / latency disclosure + first-use consent

Transparency footer below each assistant bubble: `<agent>` · `<model>` · `<token count>` · `<remote/local>` · (cost if remote). Tappable to open context detail panel.

Before first remote inference call to each provider: one-shot consent ("Send this to <provider>? Revocable in Settings → Privacy"). Persistent grant; background calls inherit OR fail-closed with notification. Satisfies modern app-store guidelines (Apple 5.1.2(i) Nov 2025; Play Data Safety).

See `forms_input.md` for the push-to-hold mic pattern.

## Anti-patterns

1. Per-token Compose recompose with no coalescing.
2. Tool-call metadata buried in raw text — render as cards.
3. Static "thinking…" placeholder while streaming. Use streaming caret + token flow.
4. No first-use remote-provider consent.
5. Agent identity inferred from context. Always surface agent name.
6. No transparency footer (token cost / model).
7. Live preview that doesn't update incrementally.
8. Conversation switcher buried 3 taps deep.
9. Edits silently applied without diff/accept.
10. No cancel-mid-stream affordance.
11. Citations missing for retrieved-source claims.
12. Memory writes invisible to the user.

## Sources

- https://newsletter.victordibia.com/p/how-good-is-anthropics-claude-design
- https://intuitionlabs.ai/articles/conversational-ai-ui-comparison-2025
- https://android.gadgethacks.com/news/google-gemini-android-app-gets-major-ui-overhaul/
- https://justainews.com/companies/openai/chatgpt-voice-mode-explained/
- https://dev.to/arshtechpro/apples-guideline-512i-the-ai-data-sharing-rule-that-will-impact-every-ios-developer-1b0p
