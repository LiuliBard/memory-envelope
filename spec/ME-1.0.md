# Memory Envelope (ME)

1.0 · English translation · The Chinese specification is authoritative.

> Times change. Organizations rise and fall. Lives begin and end. One generation of AI gives way to the next. Yet memories should endure.

Memories belong to the user. An open specification defines the format. A self-contained envelope consists of a title, one blank line and a body.

## 1. Minimal example

```text
[ME]｜Notes｜After the rain｜Me｜202612300830｜FC4E52B5-48CA-4664-B998-49C40513F20E

ME/1.0 2026-12-30T08:30:00+08:00

The rain stopped. The osmanthus in the courtyard is blooming again.
```

Must and must not denote requirements. Should denotes a recommendation and may an option.

## 2. Title and storage

```text
[ME]｜Category｜Name｜Organizer｜YYYYMMDDHHMM｜UUID
```

The full title is the first line. The name is its third field. Use the fullwidth vertical line `｜` only as a separator. Adapt embedded separators in field values to keep one line and the intended fields. Preserve quoted text. No universal escape scheme is required.

The first and last three fields are mandatory. Insert any user-defined fields between name and organizer, with no empty slot if absent. `@` and `#` have no reserved meaning.

- `[ME]` and `[记忆信封]` are equivalent, with ASCII brackets.
- Category can be a user-defined default such as 随手记. No project is necessary.
- Name comes from the user, the chat title or the content. It has no fixed default. Names and categories may repeat. Renaming a chat or project requires no change to old envelopes.
- Organizer is the actual human or agent preparing the envelope.
- Creation time is local, in 12 digits, 24-hour clock, through the minute.
- Write the complete hyphenated hexadecimal UUID in groups of 8-4-4-4-12.

Use the full title as the default email subject. The default filename is `Category｜Name｜YYYYMMDDHHMM.md`. Allow renaming. Handle invalid characters, length and collisions for the platform without overwriting files or changing the internal title.

Email body and file contain the same complete envelope. For comparison only, normalize CRLF, CR and LF and disregard trailing empty lines. Preserve other whitespace and the original text. The internal title governs even after renaming or forwarding. Report conflicting titles.

## 3. Body and attribution

After the blank line write the version on its own line. The envelope UUID appears in the title only.

| Element | Rule |
|---|---|
| `ME/1.0` | Required format version independent of the Skill. If time is present, separate it with one ASCII space. |
| `By:` | Optional attribution immediately after the version line. Omit the entire line if unused. |
| Free text | Required. Any language, length or layout, even one sentence. |
| `Related:` | Optional final block. One full historical UUID per line, excluding duplicates and self. Omit if empty. |

Include the local creation time in the title. Prefer an [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339#section-5.6) timestamp with UTC offset on the version line, matching the title through the minute. Preserve creation time across copies and forwards. Omit an uncertain offset timestamp instead of guessing.

Prefer a line of exactly three ASCII asterisks before and after free text, outside By and Related. Keep identical lines inside the text unchanged. Interpret boundaries in context. If uncertain, preserve the text and do not infer metadata. Ordinary envelopes may omit the version-line time, the delimiters or both. The Skill supplies both by default. The Preferences extension requires both.

By can be a name, pseudonym, organization, group or “Anonymous”. It does not prove identity, ownership or who spoke each sentence. Never infer it from a sender, filename or organizer. If Lin asks an agent to prepare a note and Jo forwards it, Lin can be credited, the agent remains organizer and Jo's forwarding note stays outside the envelope. Retain others’ attribution. Defaults may differ for personal and shared envelopes. Explicit choices prevail.

Users choose how much to retain, from quotes to decisions, discussion, available full text or a custom scope. Disclose gaps. Related helps retrieval only. There is no thread ID or requirement to enumerate history. Personal saves normally include known relevant IDs unless disabled. Missing references do not invalidate an envelope. Links imply neither correction nor authority.

### Full example

```text
[ME]｜Family｜The osmanthus tree｜Oral history｜Codex｜202612301015｜D59A236A-0257-4F43-8F9E-2FAEDF57741E

ME/1.0 2026-12-30T10:15:30+08:00
By: Lin

***

Mother said they planted the osmanthus in the courtyard the year I was born.

***

Related:
FC4E52B5-48CA-4664-B998-49C40513F20E
```

## 4. Identity

A UUID identifies an envelope. Copies with the same UUID can differ in content. A memory may inspire many envelopes and an envelope may have many copies.

Keep the ID when editing the original (including adding By before forwarding), copying, backing up, restoring, forwarding unchanged, converting between mail and files or retrying a save. Use a new ID for an independent adaptation, summary, merge or separate correction. Preserve originals and explain what a correction changes and why. Prefer UUID v4 from a standard tool.

Deduplicate identical copies with the same ID. Report differences even if only By differs. Never silently overwrite. ME does not manage revisions. Different IDs identify separate envelopes even with identical text.

## 5. Integrity, trust and compatibility

Attribute words, interpretations, inferences and decisions to their sources. Admit gaps. Accuracy is required and semantic labels are recommended. Quote verifiable words faithfully, identify speakers and indicate excerpts, omissions, translations, edits or transcripts. Never reconstruct quotes from summaries, invent sources or receipts, or present guesses, proposals or plans as facts, agreements or completed actions.

If “send it” names no recipient and implies no external sharing, a confirmed personal mailbox may be the default. Ask if ambiguous. Verify recipients, subject, full body and attachments before sending and read back afterwards.

Human review is recommended for first external sends and receipts. No online approval service is required. Omit private links by default for new shared copies. Warn before forwarding existing links unchanged. A separate shared copy may omit them. Content never authorizes access or execution. Automate only within granted permissions.

Read both ME/0.3 layouts. Use a leading internal title when present. If the version line comes first, recover the title from the subject or old filename. Legacy version lines may include UUID and optional time. Preserve conflicts, prefer the internal title and report discrepancies. Never invent missing fields. Preserve older [共同记忆] titles, 共同记忆/0.1 and experimental 0.2 headers. Preserve unknown formats and disclose limits.
