# Diagnostics And Observability

Use this reference when a UX change exposes runtime state, background work, model/provider behavior, sync state, costs, permissions, errors, or any hot path that can fail after the user leaves the current screen.

## User-visible observability principle

Diagnostics are a product surface, not a developer convenience. If a feature can fail in a way users will experience, the app should expose enough status for the user or support flow to answer:

- What happened?
- When did it happen?
- What scope was affected?
- What can I do next?

Logs may support developers, but they are not a substitute for in-app health, activity, or diagnostics surfaces.

## Lockstep pattern

When adding a diagnostic status row or equivalent latest-state record, implement the whole chain:

1. **Key / schema**: stable key name plus documented JSON or data shape. Include `timestampMs` or an equivalent age signal.
2. **Publisher**: write from the hot path using structured serialization, not string concatenation.
3. **Renderer**: show the row in a human-readable Diagnostics, Health, Activity, or Support Bundle surface.
4. **Test**: prove the data round-trips and the renderer exposes the expected human-readable line.

Skipping the renderer is the common failure: the app records data but users cannot see it.

## Shape rules

- Keep diagnostic payloads flat unless nested data is genuinely required.
- Include stable IDs or names for the affected model, provider, workspace, task, agent, or route.
- Include age, duration, status, and recovery hint when useful.
- Fail soft when publishing diagnostics. Diagnostic write failures should not crash the user path, but they should be warned or surfaced where appropriate.
- Do not create a second diagnostics framework for every subsystem. Prefer a single established health/activity surface with typed rows or sections.

## UX rendering

- Fresh success can be quiet: "Synced 12s ago" or "Last run complete."
- Recoverable failure needs a CTA: Retry, Open settings, Switch provider, Download model, Grant permission, or Diagnose.
- Stale data must say it is stale. A diagnostic from yesterday must not look current.
- Background activity should be inspectable from a durable Activity or Health route, not only from a transient snackbar.

