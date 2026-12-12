---
name: group-briefing
description: "Briefs the user on everything in one Supergoggles group: main themes, key facts and anything unfinished. Use when the user asks to be briefed on, summarise or catch up on a group or project in Supergoggles."
argument-hint: '[group name]'
---

# Brief me on a group

Group: $ARGUMENTS (if empty, show `list_groups` and ask which).

1. Call `list_notes` for the group. `summarise_group` gives a quick overview to start from.
2. Read the most important notes with `get_note` or `read_article`.
3. Brief the user, kept short:
   - the main themes
   - the key facts
   - anything that looks unfinished or open
4. Name the notes behind each point. Don't change anything.
