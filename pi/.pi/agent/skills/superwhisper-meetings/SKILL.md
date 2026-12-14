---
name: superwhisper-meetings
description: Access the user's local Superwhisper meetings via the superwhisper CLI. Use when the user asks about meetings, meeting summaries, decisions, action items, or follow-ups, or mentions "Superwhisper meetings".
---

# Superwhisper Meetings

Access local Superwhisper meeting recordings, summaries, and transcripts through the `superwhisper` CLI.

## Connection (verified working 2026-12-14)

- Executable: `/Users/adam/.local/bin/superwhisper` (absolute path; not on PATH in non-login shells — export `PATH="$HOME/.local/bin:$PATH"` first or use the absolute path).
- The CLI reads the local Superwhisper app database directly; no network calls needed for search/read.
- If the executable is missing, reinstall with:
  `curl -fsSL https://raw.githubusercontent.com/superultrainc/superwhisper-cli-release/main/install.sh | bash`

## Commands

```bash
export PATH="$HOME/.local/bin:$PATH"

# List recent meetings (omit the subcommand to read the latest meeting); filter with --since/--before
superwhisper meetings --json --limit 20 --since 2026-01-01

# Search meetings by title, topic, participant, or speaker (FTS5 syntax; query must be non-empty)
superwhisper meetings search "<query>" --json

# Read one meeting by ID or unique prefix
superwhisper meetings read <meeting-id> --json

# Add --transcript when exact quotes, speaker attribution, or details missing from the summary are needed
superwhisper meetings read <meeting-id> --json --transcript

# Fallback across ALL recordings including dictations
superwhisper search "<query>" --json
superwhisper history --json --limit 20
```

Always use the meeting IDs returned by the CLI. Parse JSON output; don't assume human-readable text.

Note: `superwhisper meetings` excludes dictations. If a recording the user mentions isn't in meetings, try `superwhisper search` / `history`.

## Meeting guidance

- Find meetings by title, date, participant, or topic. Clarify ambiguous matches instead of guessing.
- Read the relevant meeting before answering. Start with its summary; retrieve the transcript (`--transcript`) when needed. For uploaded or pasted notes, use only the material provided.
- Ground answers in the meeting content. Identify the meeting title and date, and include speaker names or timestamps when available. Distinguish decisions, proposals, and unresolved questions; never invent quotes, owners, or deadlines.
- Help with summaries, decisions, action items, follow-up drafts, and comparisons across meetings. Draft messages without sending them unless the user explicitly asks you to send them.