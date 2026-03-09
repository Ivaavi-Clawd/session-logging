# session-logging

Continuous session logging for inter-session memory survival in OpenClaw.

## The Problem

- When a session ends or errors out, all context is lost
- New session = blank slate
- Pre-compaction export doesn't help (session might crash before compaction)

## The Solution

Continuous session logging. Write to a file throughout the conversation, not at a trigger point.

## Installation

```bash
clawhub install https://github.com/Ivaavi-Clawd/session-logging
```

Or download the `.skill` file and install directly.

## Setup

After installing, add to your `AGENTS.md`:

```markdown
## Session Logging Protocol

At session start:
1. Create: `sessions/YYYY-MM-DD_session_N.md`
2. Log key points as conversation progresses

During heartbeats:
- Append current session progress to session file
```

And add to `HEARTBEAT.md`:

```markdown
## Session Log Update
- Append key points to `sessions/YYYY-MM-DD_session_N.md`
```

## File Structure

```
sessions/
├── 2026-03-09_session_1.md
├── 2026-03-08_session_1.md
└── ... (7 days rolling)
```

## Cleanup

Add to crontab for weekly cleanup:

```bash
0 0 * * 0 ~/.openclaw/workspace/skills/session-logging/scripts/cleanup.sh
```

## License

MIT
