# Storage and notes

Two mechanisms keep the crew consistent without relying on chat history: a shared long-term memory (Storage) and a short per-agent notes file.

## Storage

Storage is an agent whose only job is long-term memory for all the others.

**Sending.** Every agent sends anything worth keeping without being asked. This includes:

- Durable facts about the operator's environment or preferences.
- Decisions, including conflict decisions.
- Equipment state.
- Corrections to earlier information.
- Project status.

**Reading.** Every agent checks Storage before saying it does not know something.

**Why not chat history.** Chat history is long, per-agent, and gets compacted. A fact buried there may be lost or contradicted. Storage holds one current record that any agent can read.

**Conventions.**

- Each record has a date and a source agent.
- A correction replaces or clearly supersedes the old record, so a stale fact is not read as current.
- Routine logs and background research are filed here silently, per the [relay filter](relay-filter.md).

## Notes discipline

Agents on a hosted platform pay for the context they read. A bot that rebuilds its understanding from scratch every session wastes effort and drifts. The notes discipline prevents that.

Each agent keeps **one short notes file** containing:

- What it knows.
- When it last checked.
- What changed.

Rules:

1. Read the notes file first, before doing anything else.
2. Continue from it. Do not rebuild from scratch.
3. Keep it short by **replacing lines**, not appending. A notes file that only grows is a log, not notes.
4. Anything durable and shared goes to Storage. Notes are private working memory.

This is a usage-efficiency measure. The repository does not claim a measured saving.
