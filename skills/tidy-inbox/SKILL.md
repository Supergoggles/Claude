---
name: tidy-inbox
description: "Suggests where each note waiting in the Supergoggles Inbox should go, then files the ones the user approves. Use when the user asks to tidy, sort, clear or file their Supergoggles Inbox."
---

# Tidy the Inbox

1. Call `list_inbox` and `list_groups` (and `list_topics` for groups that have them).
2. For each Inbox note, suggest a group, and a topic if useful, as a short list: note title → group › topic. Suggest a new group only when nothing existing fits, and say so.
3. Ask the user to confirm or change the suggestions. Move nothing yet.
4. After the user agrees, call `move_note` for each approved note (and `create_group` / `create_topic` only for new ones they approved).
5. Report what moved where in a short list.
