---
name: weekly-digest
description: "A short digest of everything saved to Supergoggles in the last 7 days, grouped by theme. Use when the user asks \"what did I save this week?\", for a weekly roundup, recap or digest of their Supergoggles notes."
---

# Weekly digest

1. Call `recent_notes` with `since_days: 7` (raise `limit` if there are many). Use `get_note` for any note whose summary is too thin to place.
2. Group the notes by theme, not by type or day.
3. Write a short digest: one line per theme naming the notes in it, then the one or two things most worth coming back to and why.
4. Don't change anything in the notebook.
