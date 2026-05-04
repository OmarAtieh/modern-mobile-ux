# Workstyle Quality

Use this reference when a mobile UI change is more than a throwaway sketch: implementing screens, reviewing a diff, preparing a ship, or deciding whether a change is ready to call done.

## Definition of ready

A finished UX change is:

- **Complete**: the requested user behavior exists, including loading, empty, error, permission, offline, and large-text states.
- **Verified**: tests or device checks prove it works. Compile success alone is not a UX proof.
- **Clean**: no TODO stubs, dead branches, duplicate state, or one-off components that should be shared primitives.
- **Traceable**: a new maintainer can follow user action to output without reading the whole session history.
- **Observable**: hot paths expose user-facing diagnostics or status, not only logs.
- **Theme-coherent**: every supported theme, mode, accent, background, and text-scale axis remains intentionally handled.
- **Reviewed**: self-critique findings are fixed, not merely listed.

## Traceability rules

- Keep one source of truth per concept. Scope, active agent, model, selected tab, theme prefs, and permission state should not be copied into independent per-screen stores.
- Prefer named helpers over long inline branches. If a function crosses roughly 150 lines or contains several unrelated regions, extract the new behavior and clean the touch site.
- Branches should be visible near the top of the code path. Do not bury product decisions deep inside rendering details.
- Comments explain why a rule exists or why a tradeoff is deliberate. They do not narrate obvious code.

## Review scan

Before shipping, scan for:

- Silent catches in runtime, model, agent, skill, memory, or persistence paths.
- Hardcoded colors, typography, shape, or motion that bypass the design system.
- New UI state that cannot be reproduced from a single store or persisted source.
- New hot paths that fail without diagnostics or recovery guidance.
- UI text with no localization, RTL, or 200 percent font-scale consideration.
- Components that work in one theme but become illegible or off-brand in another.

## Fast feedback vs final gate

Targeted checks are useful during iteration: run the tests most likely touched by the diff, then inspect the visual states that changed. Before declaring ready, run the project-level final gate for the repository you are in. If the app has a full build, unit-test, screenshot, or device checklist, that final gate wins over any faster loop.

