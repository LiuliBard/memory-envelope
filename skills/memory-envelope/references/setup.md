# Setup and preferences

## First use

Check mail search, read and send capabilities, file access, persistence and cross-chat triggers. Request access only as needed. Never send or write a probe. Group questions that need the user.

Without persistence, explain the session limit once and continue. The user may still create or import settings.

With persistence but no record, honor a choice already made. Otherwise ask in the user’s language and wait.

> How would you like to start?
>
> 1. Create new settings.
> 2. Import existing settings. Give the mailbox or folder containing your Preferences envelope.
> 3. Skip setup and continue.

**New.** Ask only for missing storage details (email, folder or both and where). Keep stated preferences and use [defaults](preferences.md) for the rest. Then ask once.

> Save a Preferences envelope so you can reuse these settings on another device or with another agent?

If unpublished, explain that another agent cannot yet import these settings from that location.

**Import.** Follow [Preferences section 1](preferences.md). Search only the specified location for Preferences envelopes. Do not open ordinary memories. Verify full title, source and sent records where possible. Import the latest valid snapshot and resume without asking about each field.

- Help the user authorize access when needed. Report inaccessible sources separately from empty results.
- If none found, explain coverage and offer retry, new or skip. Do not broaden the search or silently adopt defaults.

**Skip.** Use defaults. Draft without a destination and ask only when needed.

If supported, store preferences or the skip choice in personal storage outside the Skill. Explain any limits on cross-chat triggers.

## Manage settings

- View and edit locally. Sync, publish or restore only on request. Keep overrides on pull and do not push changes back automatically.
- Compare remote changes and validate the complete snapshot against the [schema](preferences.schema.json). Use a new UUID and creation time. Check before saving and read back under Skill section 4. Show differences and obtain confirmation before republishing a historical snapshot.
- Fall back per invalid preference and report together. Keep current settings on parse failure, unknown version or conflict. Preserve unknown same-major fields without executing them. Do not republish with losses. Settings grant no access or sharing permissions.
