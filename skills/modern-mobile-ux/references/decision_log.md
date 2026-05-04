# Decision log (template)

This file is a **scaffold for the consuming app to populate**. The skill ships it empty so you have a place to write down UX choices your team has locked in — without polluting the generic skill content.

## Why a decision log

UX work re-treads the same arguments every six months: bottom nav vs side nav, sheet vs route, on-blur vs on-change validation. A decision log is your team's append-only record of what was decided, when, why, and by whom. Reading it before a re-litigation is the cheapest way to avoid the same conversation twice.

## Reading rules

- **Read this file before proposing alternatives** to anything in it.
- A decision can always be revisited — but the bar is "evidence the rationale no longer holds," not "I'd do it differently."
- If you change a logged decision, append the new entry below, mark the old one as **superseded**, and link the conversation that drove the change.

## Format

`YYYY-MM-DD · <decision> · <rationale> · <citation>`. Newest first.

Each entry should answer:
1. **What** — the concrete UX choice.
2. **Why** — the user-visible upside (link to evidence: bug report, transcript, A/B test, user-research note).
3. **Who** — the person or group that signed off.
4. **Where** — the part of the codebase / docs this affects.

## Template entry

```
## YYYY-MM-DD · <one-line decision title>

**Decision:** <one paragraph, concrete>

**Rationale:** <why — user-visible upside, evidence>

**Sign-off:** <name / group>

**Citation:** <link to doc, transcript, ticket, or memory note>

**Affects:** <files / surfaces / hard rules in SKILL.md>

---
```

## Empty log

The consuming app populates this section. The skill ships it blank — no project-specific decisions live here.

```
(no entries yet — add your first below)
```

---

## Worked example (illustrative, NOT an actual decision)

To show the format in action. Delete or replace when you start logging real decisions.

```
## 2026-XX-XX · Bottom-stacked secondary tabs above bottom nav (example)

**Decision:** When a primary destination hosts secondary tabs, render them in a `SecondaryTabRow` directly above the bottom nav. Top tab bars are an outdated pattern for our app.

**Rationale:** Internal usability test (N=12 power users) showed top-tab discovery fail rate of 40% on > 600dp displays — users missed the tab row entirely. Bottom-stacked also resolves a long-standing thumb-reach complaint.

**Sign-off:** Mobile UX lead, 2026-XX-XX standup

**Citation:** internal usability report `usability-2026-XX.md`

**Affects:** `references/navigation.md` "Secondary destinations" section, hard rule #1 in SKILL.md.

---
```

## Cross-reference

When a decision constrains the SKILL.md hard rules (e.g. "we always render at 200% font scale, no exceptions"), reference the rule number from SKILL.md so future readers can find both ends of the link.

When a decision contradicts a default in this skill, that's fine — log it, but be explicit. The skill is opinionated, not coercive.
