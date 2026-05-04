# Settings architecture, sync, backup + restore, export / import / portability, deletion + retention

Owns: how settings are organized, sync state UX, backup + restore, data export / import, deletion + retention. Q2 2026 currency.

## Settings architecture

A flat list of 40 toggles is hostile. Group by **what the user wants to change**, not by what subsystem owns each switch.

**Top-level categories (suggested):**

| Category | Holds |
|---|---|
| **Account** | Profile, sign-in/out, identity, multi-account |
| **Appearance** | Theme (auto/light/dark), accent, font-size, density |
| **Privacy** | Permissions, consent grants, transparency, telemetry |
| **Notifications** | Channels, importance, quiet hours |
| **Storage** | Cache size, downloaded items, clear cache |
| **Data** | Export, import, sync, backup, delete account |
| **Advanced** | Developer / power-user toggles, diagnostics |
| **About** | Version, licenses, terms, support |

**Settings layout:**
- One screen per category; tap → drill in.
- On medium+, list-detail (categories left, content right).
- Each row: label · current-value subtitle · ▸ chevron.
- Toggles inline where the setting is binary; routes for anything with sub-options.

## Search-in-settings

Any settings tree with > 15 leaves needs a search bar at the top. Material 3 `SearchBar` filters the entire tree and highlights matches.

Settings search returns:
- Direct matches (label or known synonym).
- Description-text matches.
- Category breadcrumb so users learn where things live.

## Settings sub-screens

Each sub-screen follows the same chrome contract as primary destinations (see `references/chrome.md`). Title row carries the category name + back arrow. No sub-tabs inside Settings (would be a depth-3 nav, anti-pattern).

## Sync state UX

If the app syncs:

- **Last-sync indicator** — small text on relevant surfaces ("Synced 3 minutes ago"). Tap → sync detail sheet.
- **Pending writes** — per-row pending pill (see `references/state_surfaces.md`).
- **Offline-first signals** — any cached read is rendered immediately with a "stale since X" indicator if old.
- **Conflict resolution** — see `state_surfaces.md`.
- **Manual sync trigger** — pull-to-refresh on sync-able surfaces; explicit "Sync now" in Settings → Data.

If the app is **local-first** (no remote sync):
- No global sync banner.
- Per-feature pending states for any individual remote calls (e.g. remote inference in an otherwise local app).
- Settings → Data still has "Export" and "Backup" — sync's absence is not data-portability's absence.

## Backup + restore

Users expect backups. Even local-first apps benefit:

- **Automatic backup:** Android Auto Backup (manifest `allowBackup="true"` + `<full-backup-content>` filter) — per-user encrypted, to Google Drive.
- **Manual backup:** Settings → Data → "Back up to file" exports a single archive the user saves anywhere.
- **Restore:** on first launch after install, detect a pending Auto Backup and offer to restore. Manual: "Restore from file" → picker.

Backup must be a single archive (not a folder). Restore is destructive — confirm with summary ("Replace 247 local items with 1,892 from backup?"). Show backup file size + last backup timestamp in Settings.

## Data export / portability

Per modern privacy regulation (GDPR right to data portability, comparable laws elsewhere) and platform expectations:

- **Export everything** — Settings → Data → "Export all my data". Output is a single archive (zip) containing JSON / CSV per data type + a README.md describing the schema.
- **Selective export** — per-scope or per-conversation export for power users.
- **Format choices** — JSON for machine readability, plain text or markdown for human readability.
- **Timestamps + metadata** — export includes when each item was created, edited, last-synced.

Export is **not** a one-time CSV dump that loses 30% of the data. It's the user's actual content.

## Data import

If the app accepts data from elsewhere (other apps, prior backups, supported formats):

- Settings → Data → "Import" → file picker.
- Validation on import: schema check, size limits, MIME check.
- Preview before commit: "Importing 247 items into <scope>. [Continue] [Cancel]".
- Conflict policy: skip duplicates / overwrite / keep both — surfaced as a one-time choice.
- Failure handling: partial-success surfaces what worked + what didn't, with retry on failures.

## Deletion + retention

- **Per-item delete:** soft-delete first (Trash / Archive) for a retention window (default 30 days, recoverable in one tap); hard-delete after retention or via explicit "Delete forever".
- **Bulk delete:** long-press → bulk-select → delete (`interaction.md`); confirmation dialog for ≥ 10 items or unrecoverable.
- **Delete account / all data:** Settings → Data → "Delete account & data". Two-step confirm (first dialog explains counts and scopes; second requires typing account name or "DELETE"). After confirm: clear local DB, revoke remote tokens, sign out, navigate to onboarding. Legal requirement in many jurisdictions.
- **Retention policy disclosure:** plain-language description of how long deleted items stay recoverable, when caches clear, when telemetry expires.

## Cache vs data

Cache is recoverable from server / re-download — clear-cache is safe. Data is user content — clear-data is destructive, confirm. Settings → Storage shows both with separate clear actions; don't lump them.

## Versioning UX (for data)

Migrate silently when safe; surface a one-time progress sheet for slow migrations. For breaking changes: one-time migration screen with explanation + backup-before-migrate option. Never silently drop fields; if you can't migrate, tell the user.

## Multi-device data UX

Settings → Account: device list with last-active timestamp + per-device "Sign out". Cross-device sync state per device. "This device only" toggle for content the user doesn't want syncing.

## Anti-patterns

1. 40-item flat settings screen with no categories.
2. No search-in-settings on a large tree.
3. Sync state hidden three taps deep, no last-sync indicator.
4. Backup file is a folder of files instead of one archive.
5. Restore overwrites local without confirmation.
6. "Export" produces a CSV missing half the data.
7. No retention policy disclosure.
8. Delete-account that doesn't actually delete remote data.
9. Cache lumped with data — clearing one zaps both.
10. Schema migration that silently drops fields.
11. No multi-device sign-out (a stolen phone keeps your data forever).

## Sources

- https://developer.android.com/guide/topics/data/autobackup
- https://m3.material.io/components/lists/overview
- https://gdpr.eu/article-20-right-to-data-portability/
- https://developer.android.com/training/data-storage
- https://m3.material.io/foundations/privacy
