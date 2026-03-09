---
name: session-logging
description: Continuous session logging for inter-session memory survival. Use when you want to persist conversation context between sessions, prevent memory loss on session crashes, or maintain a rolling archive of session history. Automatically creates session files, appends key context throughout conversations, and cleans up old files weekly.
---

# Session Logging

Ensures conversation context survives session crashes, errors, and restarts.

## The Problem

- When a session ends or errors out, all context is lost
- New session = blank slate
- Pre-compaction export doesn't help (session might crash before compaction)

## The Solution

Continuous session logging. Write to a file throughout the conversation, not at a trigger point.

## Setup

After installing this skill, add to your `AGENTS.md`:

```markdown
## Session Logging Protocol

At session start:
1. Create: `sessions/YYYY-MM-DD_session_N.md`
2. Log key points as conversation progresses

During heartbeats:
- Append current session progress to session file
- Keep concise but capture decisions, important info
```

And add to `HEARTBEAT.md`:

```markdown
## Session Log Update
- Append key points to `sessions/YYYY-MM-DD_session_N.md`
```

## Usage

### At Session Start

```bash
# Create sessions folder if not exists
mkdir -p ~/.openclaw/workspace/sessions

# Create today's session file
# Check if session_1 exists, if so create session_2, etc.
```

### During Session

Periodically append to the file:
- Key decisions made
- Important information discovered
- Context worth preserving
- Anything you'd want to know if this session crashed

### File Format

```
sessions/
├── 2026-03-09_session_1.md
├── 2026-03-09_session_2.md   # if multiple sessions same day
├── 2026-03-08_session_1.md
└── ... (7 days rolling)
```

### Template

```markdown
# Session N - YYYY-MM-DD

**Started:** HH:MM TZ
**Status:** Active

## Topics Covered
- Topic 1
- Topic 2

## Key Decisions
- Decision 1
- Decision 2

## To Remember
- Important info
- Context for future sessions
```

## Cleanup

Run the cleanup script weekly to remove files older than 7 days:

```bash
~/.openclaw/workspace/skills/session-logging/scripts/cleanup.sh
```

Or add to crontab:

```bash
# Weekly cleanup (Sundays at midnight)
0 0 * * 0 ~/.openclaw/workspace/skills/session-logging/scripts/cleanup.sh
```

## Retention

- Default: 7 days rolling
- Adjust cleanup script `+7` to change retention period

## Integration with Memory System

This complements, not replaces:
- **MEMORY.md** — Long-term curated memory
- **memory/*.md** — Daily notes
- **mem0** — Semantic facts
- **sessions/*.md** — Full session context (safety net)

Session files are for crash recovery and recent context. MEMORY.md is for long-term wisdom.
