# Release Validation

Use this reference when preparing testing instructions, validating a UI ship, or converting implementation work into user-runnable scenarios.

## Scenario shape

Each meaningful user-facing change needs one scenario:

```markdown
## Scenario N - <name>

**Setup:** <starting state, data, permissions, account, theme, or device posture>

**Steps:**
1. <user action>
2. <user action>

**Pass signals:**
- <visible behavior the tester can confirm>
- <diagnostic/status surface if internal state matters>

**Negative control:** <what should not happen>

**Fail signals:** <specific broken states>

**Rollback:** <how to revert or return to the previous stable state>
```

## Rules

- Make scenarios runnable from the app or product UI. Do not require logcat, shell commands, database inspection, root access, or developer-only state unless the change is explicitly developer infrastructure.
- Every scenario has a negative control. Without one, the tester can only confirm that something happened, not that the right behavior happened.
- If internal state matters, surface it through a diagnostics or health-check UI and cite that route in the scenario.
- Split unrelated changes into separate scenarios. A single scenario should fail for one understandable reason.
- For pure internal changes, say there is no user-facing behavior change and cite the verification command or test surface that proves it.

## Coverage checklist

For UI releases, include at least one check for:

- Default happy path.
- Empty or first-run state.
- Error or recovery path.
- Large text at 200 percent.
- RTL or non-English layout if the surface has meaningful text or directionality.
- Theme/mode combinations when the product supports multiple visual systems.

