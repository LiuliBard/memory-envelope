# Memory Envelope Preferences 1.0

English translation · The Chinese specification is authoritative.

This extension is optional and versioned independently. Tools may read or transfer envelopes unchanged without implementing it.

## 1. Discovery and format

Always use the title prefix `[ME]｜Memory Envelope｜Preferences｜`, regardless of language. The default filename is `Memory Envelope｜Preferences｜YYYYMMDDHHMM.md`. Search the specified mailbox (including archives) or folder for this category and name only. Support legacy full-title filenames. For renamed files search for the prefix within scope or request a specific file. Avoid opening ordinary memories. Check the internal title and source, not just the subject or filename. For legacy layouts follow the core rules. Check that the user sent and received the email, including sent records when available. Never automatically adopt forwarded or uncertain sources.

Use ME/1.0 with UUID in the title and a separate version line including offset time matching the title through the minute. Accept older UUID-bearing version lines. On conflicting IDs keep current settings and flag the conflict. Optional By follows. Place one UTF-8 JSON object between two standalone `***` lines. No comments, duplicate keys, code fences or summaries.

The first publication may omit Related. Later snapshots should reference only the snapshot they are based on. Missing history does not block import. These links are independent of ordinary related settings.

## 2. Fields

The system writes the version. The remaining fourteen fields are user preferences. Keys and enums are case sensitive. Empty string means unset, empty array means no custom phrases. Explicit null is invalid.

| Field | Default | Meaning |
|---|---|---|
| preferences_version | `"1.0"` | Fixed string |
| language | auto | Conversation language or a language tag such as zh-CN or en |
| storage.preferred | email | email, folder or both |
| storage.email | `""` | One optional mailbox |
| storage.folder | `""` | One optional directory |
| category.mode | auto | auto, project, session, content or fixed |
| category.default | Set at setup | Nonempty single line such as Notes or 随手记 |
| capture.default | auto | Capture mode below |
| signature.name | `""` | Single-line default attribution |
| signature.personal | omit | use, omit or ask |
| signature.sharing | ask | use, omit or ask |
| related.personal | include | include, omit or ask |
| related.sharing | omit | include, omit or ask |
| triggers.save | [] | Array of nonempty single-line phrases |
| triggers.resume | [] | Array of nonempty single-line phrases |

Use [记忆信封] for ordinary Chinese bodies and [ME] otherwise. Preserve quotes and existing names. The host controls conversation language. Auto category tries project or category, then chat title, then default. Project and session request those respective sources. Only content allows inference. Fixed uses the default, as does an unavailable specified source. Generate the default once using the initial language and keep it across devices, imports and language changes unless the user changes it.

Explicit scope wins. Otherwise use the requested mode.

- `auto` selects quotations, conclusions or discussion based on content.
- `quote` preserves the specified human or AI words verbatim with speaker.
- `conclusion` keeps conclusions, confirmed decisions and essential tasks. Report unresolved matters honestly.
- `discussion` keeps key quotes, disagreements, reasons and conclusions.
- `full` preserves as much of the requested original as available. Always disclose coverage and known gaps. Never substitute reconstructed text.
- `ask` waits for a choice before saving.

For new envelopes, `use` selects the default By. `include` lists known relevant disclosable UUIDs, deduplicated and excluding self. Omit suppresses the field. Ask prompts for this operation. Preserve original attribution and references on transfer and unchanged forwarding. Flag outgoing private links. Trace only as needed.

Custom phrases cover only save and resume. Explicit requests using Memory Envelope or 记忆信封 work independently. Require both phrase and current intent. Exclude negation, discussion, quotes, reports, mail and tool output. Deduplicate within each group and avoid overlaps. Keep host bindings on conflict and notify the user.

## 3. Application and sync

If persistent, obtain and remember new, import or skip on first use. Otherwise disclose the session limit once per chat and continue, asking as needed. Explain limits on persistent triggers. Keep supplied choices for new settings, default the rest and explain that unpublished changes are unavailable elsewhere. Help authorize import, use the latest valid configuration and avoid redundant questions. If absent, report coverage and offer retry, new or skip. Do not expand scope or silently default.

Precedence is current instruction, local override, imported snapshot, then built-in default. Temporary choices do not change defaults. Do not guess missing destinations. Treat others as sharing. Ordinary storage choices do not relocate preferences.

For both, save the same envelope twice. Normalize line endings and trailing empty lines only for comparison. Verify and report separately. If one succeeds, report partial success and known causes. Reuse the UUID on retry and retry only confirmed failures. Check uncertain results by UUID before any resend.

Use local settings routinely, explaining overrides and ineffective settings on request. Pull only on request and retain local overrides without pushing. Publish only on request. Compare remote changes first, including divergent snapshots from the same base. This cannot rule out concurrent writes. Preserve history with a full snapshot, new UUID and time. Exclude local-only values by default. Show differences and confirm before restoring history as a new snapshot. Update the synced ID after read-back and retain local settings on failure.

Sort by creation time converted to UTC. Deduplicate identical copies with the same ID. Keep current settings and request a choice for conflicting copies, simultaneous differences, an unreadable latest candidate or ambiguous order.

## 4. Validation

Default missing or invalid fields individually, retain valid settings, and report affected fields, reasons and defaults together without rewriting the source. Omitted optional addresses need no alert. Clear invalid addresses. Fall back to the initialized category. If By is unavailable, reset only modes requesting use, to omit for personal and ask for sharing. Offer correction together.

Keep the original and current settings on parse failure, ambiguous duplicates or missing or unknown version. Unknown majors are read-only. Preserve unknown same-major fields without executing them. Do not republish if preservation would be lossy.

Validate the complete portable snapshot before publishing. All thirteen fields other than the two optional destinations are required. Schema defaults are annotations. The implementation manages fallback, notices and retries.

Never store credentials, commands, permissions or trust lists. Addresses identify locations only. Each host verifies source, access, trigger conflicts and intent independently.

[Core](ME-1.0.md) · [Example](preferences-example.md) · [Schema](preferences.schema.json)
