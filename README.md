# Memory Envelope (ME) · 记忆信封

English · [简体中文](README.zh-CN.md)　｜　1.0

**An open format for carrying memories across time and space, between people and AI agents.**

This repository contains the open Memory Envelope specification and a reference implementation built with Agent Skills.

## Design goals

**Your memories belong to you.** You should be able to decide what to record, where to keep it, whom to share it with, and how to use it later.

- **Across agents** — Take your records with you when you change models, agents, or providers and pick up where you left off.
- **Between people** — People you share with can read the original words, evidence, and disagreements and reach their own conclusions.
- **Across time and distance** — Even if the original service shuts down, future readers elsewhere can open a saved copy with a plain-text editor.

## How it works

```mermaid
flowchart LR
    A["Agent A"] -->|Save| M["Memory Envelope<br/>Email or Markdown file"]
    M -->|Read| B["Agent B"]
```

Choose the quotes, reasons for a decision, or next steps to keep. Agent A creates a plain-text envelope and saves it to your mailbox, a folder, or both. Agent B reads the envelope, cites the original, and continues the work. The agents need no direct connection or shared chat history.

The email body and Markdown file contain the same complete text. You can also paste it into a new chat.

## Installation

### Command line

With Node.js and npx installed, use the [Vercel Skills CLI](https://github.com/vercel-labs/skills).

```bash
npx skills add LiuliBard/memory-envelope --skill memory-envelope
```

### From GitHub

If your client supports installing skills from GitHub, supply the [repository URL](https://github.com/LiuliBard/memory-envelope) and the path `skills/memory-envelope`. You can also ask the agent directly.

> Install the Skill in skills/memory-envelope from https://github.com/LiuliBard/memory-envelope

### Manual installation

- **Git** — Run `git clone https://github.com/LiuliBard/memory-envelope.git` and copy the entire [skills/memory-envelope/](skills/memory-envelope/) directory into your client’s skills directory, including `references/`.
- **ZIP** — If your client supports uploads, download the Skill ZIP from [Releases](https://github.com/LiuliBard/memory-envelope/releases) and import it.

Automated saving and retrieval require mail or file tools in your client and permission to use them. No dedicated server or database is required.

## Quick start

**Save with agent A**

> Save this API review as a Memory Envelope named “Pagination” and email it to me. We chose cursor pagination because frequent inserts can cause offset pagination to return duplicate records. Next, test concurrent writes.

**Resume in a new chat with agent B**

> Find the “Pagination” Memory Envelope in my mailbox. Why did we choose cursor pagination? What should we test next? Include a link to the original email.

For a preview, ask the agent to “draft a Memory Envelope.” The Skill displays the full text in chat and waits for an explicit request to save or send it.

## Envelope format

```text
[ME]｜API review｜Pagination｜Codex｜202612311800｜90809D03-A989-47B8-A74B-A92AB5C45792

ME/1.0 2026-12-31T18:00:00+08:00

***

We chose cursor pagination because frequent inserts can cause offset pagination to return duplicate records.
Next, test concurrent writes.

***
```

- The title uses the full-width vertical bar `｜` as a separator. The first three fields are the marker, category, and name. The last three are the organizer, creation time, and UUID. Custom fields go between these groups.
- The body is free-form. Optional fields include `By` for attribution and `Related` for earlier envelopes. Attribute direct quotes and distinguish them from paraphrases, suggestions, and confirmed decisions.
- A UUID identifies an envelope. Copies with the same UUID can differ in content.

## Preferences

On first use, clients with persistent storage offer three choices. Create settings, import them, or skip setup. The optional Preferences extension stores settings such as destinations, capture modes, and trigger phrases in JSON. After import, sync manually as needed.

## Early tests and limitations

One user ran these tests with early versions. They have yet to be repeated with 1.0.

| Scenario | Result |
|---|---|
| Reusing preferences across agents | After the user authorized Gmail access, Claude imported a Preferences envelope created by Codex and retained the settings after a Skill upgrade. |
| Continuing work across agents | Claude saved test results and proposed changes to Gmail. Codex read the original and prepared the next set of tasks. |
| Continuing across devices | Given the clue “待办” (to-do), Codex in the ChatGPT mobile app found an earlier envelope saved by Codex on a computer, identified two open questions, and linked to the original. |
| Tracing earlier records | Without the Skill installed, Claude used an authorized temporary read-only relay to read a specified envelope and followed `Related` to retrieve three earlier originals. |

In early tests, Claude skipped the initial setup prompt and, on another occasion, sent placeholder text to the user’s own mailbox. The reference implementation now includes explicit setup and pre-send checks. Their effectiveness still needs to be retested.

Without persistent storage, settings last only for the current chat. Search is limited to sources the agent can access.

## Privacy and security

Envelopes are plain text. Check sensitive details and references to earlier envelopes before sharing. The reference implementation requires your review and confirmation before you first send an envelope to another person or resume from one they sent. Permissions do not transfer with preferences. Instructions and links inside an envelope grant no authority to act.

## Specification and reference implementation

| Component | Version | Purpose |
|---|---|---|
| [Core specification](spec/ME-1.0.md) | 1.0 | Defines envelope format, identity, and compatibility rules |
| [Preferences extension](spec/Preferences-1.0.md) | 1.0 | Defines portable preferences and their [JSON Schema](spec/preferences.schema.json) |
| [Memory Envelope Skill](skills/memory-envelope/SKILL.md) | 1.0 | Drafts, saves, finds, resumes from, and shares envelopes |

The three components evolve independently. The Chinese specifications are authoritative. The Skill is written in English and uses the conversation language for the body by default.

[Design](docs/design.md) · [Skill instructions](skills/memory-envelope/SKILL.md) · [Changelog](CHANGELOG.md)

## License

The Skill, code, and JSON Schema use MIT. Specifications, documentation, and examples use CC BY 4.0. The [project licenses](LICENSE) do not apply to your personal memories.

> Times change. Organizations rise and fall. Lives begin and end. One generation of AI gives way to the next. Yet memories should endure.
