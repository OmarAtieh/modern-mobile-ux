# Onboarding, permissions, privacy, profile + identity

Owns: first-run experience, progressive permission requests, privacy disclosures, consent / revocation paths, profile + multi-user / multi-account, sensitivity classes for data. Q2 2026 currency.

## Onboarding philosophy

The best onboarding is **none** — drop the user straight into a working state with empty-state CTAs guiding them. When that's not possible (account creation, mandatory permission, identity setup), keep onboarding to the *minimum* steps needed to make the first task succeed.

**Anti-pattern:** five-screen carousel of "look at all the features" before the user touches anything. Users skip these; they don't retain anything.

## First-task flow

Define the **first task**: the smallest thing a new user wants to do (send first message, save first item, configure first agent). Onboarding's job is to remove obstacles to the first task.

- **No account required for browse / try.** Defer login until the user wants to save / sync.
- **Pre-fill defaults** — a starter scope, a sample item, a tutorial-mode toggle.
- **Visible first-task CTA** — empty state that says "Try [first task]" rather than "Get started" (which is generic).

## Progressive permissions

Request runtime permissions only when the feature is about to be used, never at app start:

- Mic permission → on first mic-tap.
- Camera permission → on first attach-camera tap.
- Notifications (Android 13+) → after the user does the first thing that would generate notifications.
- Location → only if a location-aware feature is used.

**Permission rationale dialog:** before the system permission prompt, show a one-paragraph "why" sheet:

```
Voice input needs your microphone.
We only listen while you hold the mic button.
Audio stays on this device unless you ask to send it.

[ Continue ]   [ Not now ]
```

Then the system prompt fires. If denied:

- Show inline disabled state on the affected feature ("Voice off — enable in Settings").
- Provide a "Request again" CTA that opens system Settings if permission was denied with "Don't ask again."

## Permission revocation paths

For every permission your app holds:

- **In-app revocation:** Settings → Privacy → Permissions, listing each permission with its consent timestamp + a revoke button.
- **System Settings deep-link:** "Open system settings" link for cases where the platform manages the bit.
- **Graceful degradation:** revoking a permission shouldn't crash the app or hide the UI; it should disable the affected features and explain why.

## Data-sensitivity classes

Classify the data your app handles. Treat each class consistently:

| Class | Examples | Treatment |
|---|---|---|
| **Public** | App version, public model names | No special treatment. |
| **User-content** | Messages, notes, files | User owns. Visible in export, deletable. |
| **Identity** | Email, phone, OAuth sub | Encrypted at rest. Required for auth; separable for export. |
| **Sensitive** | Health, location, biometrics | Explicit per-feature consent. Never logged. Never sent to third party without re-consent. |
| **Secret** | API keys, OAuth tokens, passwords | Android Keystore / `EncryptedSharedPreferences`. Never logged. Never displayed in full. |

This skill doesn't prescribe a specific framework — but every UX surface that touches sensitive or secret data needs a deliberate consent moment + a visible revocation path.

## Consent timing

| Action | Consent moment |
|---|---|
| Send data to a remote API for the first time | First-use dialog: "Send to <provider>? [Allow] [Cancel]". Persistent grant; revocable. |
| Enable analytics / telemetry | Opt-in in onboarding or settings. Never default-on. |
| Background location | Two-step: foreground first, background only when the feature genuinely requires. |
| Crash reporting | Opt-in. Default off in privacy-first apps. |

Modern app-store guidelines (Apple Guideline 5.1.2(i) Nov 2025; Play Data Safety) require explicit per-provider consent for AI / LLM features. Bake this in.

## Transparency

A transparency surface (Settings → Privacy or Settings → Data):

- What data the app stores locally — counts (e.g. "1,243 messages, 28 conversations").
- What data has been sent off-device — by provider, with timestamp of last send and total sent.
- "Export" CTA — see `references/settings_data.md`.
- "Delete everything" CTA — gated by confirmation; clears local + remote where possible.

## Profile + identity

For apps that have user profiles:

- **Avatar** — initials fallback when no photo; never a generic "person" silhouette as the only state.
- **Display name** — editable; separate from email / username.
- **Profile sheet** — accessible from chrome user-menu; shows avatar, name, account email, sign-out.
- **Multi-user / multi-account** — pull-down account switcher in profile sheet; each account has its own data scope; switching is instant.

## Multi-user / multi-account

**Multi-user (multiple humans, one device):** distinct accounts, distinct data; switching never leaks across; account switcher via avatar tap; "Add account" + "Sign out"; per-account settings / scope / theme.

**Multi-account (one human, multiple identities — work / personal):** visible identity per scope; cross-identity search optional and off by default; clear visual distinction when in the secondary identity.

## First-run hint surface

After onboarding completes, the first time the user lands on a primary destination, show one inline hint banner:

```
ℹ Tap + to make your first item.
                                        [ Got it ]
```

Per `references/microcopy.md` "Progressive disclosure". One per surface, dismissible, persistent dismiss state.

## Anti-patterns

1. Five-screen onboarding carousel of features.
2. Permission requests at app start (camera + mic + location all upfront).
3. No rationale dialog before system permission prompt — user denies and leaves.
4. Permission denied → feature disappears with no explanation.
5. No in-app revocation path; user must hunt in system Settings.
6. Sensitive data logged in stack traces or analytics events.
7. Default-on telemetry without consent.
8. Profile sheet with no sign-out / no delete-account path.
9. Transparency surface that says "we use your data" without specifics.
10. App-store-policy violations on AI consent (now actively enforced).

## Sources

- https://developer.android.com/training/permissions/requesting
- https://developer.android.com/training/permissions/explaining-access
- https://m3.material.io/foundations/privacy
- https://dev.to/arshtechpro/apples-guideline-512i-the-ai-data-sharing-rule-that-will-impact-every-ios-developer-1b0p
- https://developer.android.com/training/articles/keystore
- https://developer.android.com/topic/security/data
