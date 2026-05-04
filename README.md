# Modern Mobile UX Skill

Android / Jetpack Compose UX playbook packaged as a Codex skill.

This repo contains one installable skill:

```text
skills/modern-mobile-ux/
```

It was extracted from the NajmLM Claude Code skill folder and adapted for Codex conventions:

- `reference/` renamed to `references/`
- `agents/openai.yaml` added for Codex UI metadata
- reusable quality, validation, diagnostics, theme-coherence, and visual-artifact guidance distilled into public-safe references
- project-specific worktrees, hooks, release scripts, and private implementation inventories left out

## Install From GitHub

After publishing this repo, install the skill with Codex's skill installer:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo <owner>/najmlm-modern-mobile-ux-skill \
  --path skills/modern-mobile-ux
```

Restart Codex after installing so the new skill is discovered.

## Local Install

For local testing:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/modern-mobile-ux "${CODEX_HOME:-$HOME/.codex}/skills/"
```

## Validate

```bash
python3 ~/.codex/skills/.system/skill-creator/scripts/quick_validate.py \
  skills/modern-mobile-ux
```

## Version

Initial release target: `v0.1`.

