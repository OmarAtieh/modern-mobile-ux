# Artifact Port Map

This skill was packaged from a working Android agent-app environment and its Claude Code-side design artifacts. This map records what was ported for v0.1 and what was deliberately left out.

## Ported directly

- `modern-mobile-ux/SKILL.md`, examples, and UX references: renamed from `reference/` to Codex-style `references/`.
- UX patterns for navigation, chrome, state surfaces, forms, accessibility, AI chat, adaptive layout, lifecycle, onboarding/privacy, settings/data, performance perception, and microcopy.

## Distilled into generic references

- Quality gate and review practices became `workstyle_quality.md`.
- Validation-doc skill became `release_validation.md`.
- Diagnostics-row skill became `diagnostics_observability.md`.
- Theme/skin inventory became `theme_coherence.md`.
- Visual design and generated-artifact doctrine became `visual_artifact_quality.md`.

## Not ported into the installable skill

- Project-specific hooks and local build scripts.
- Worktree contents.
- Version-specific ship auditors and release rituals tied to one app's version train.
- Private paths, product names inside reusable rules, and implementation inventories with file-by-file status.

## Rule for future ports

Port behavior, decision criteria, and reusable review checks. Do not port private implementation coordinates unless the consuming repo explicitly wants a project-specific fork.
