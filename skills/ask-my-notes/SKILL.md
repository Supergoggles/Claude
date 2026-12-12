---
name: ask-my-notes
description: "Answers a question from what the user has saved in Supergoggles, naming the notes used. Use when the user asks a question about their own saved material, e.g. \"according to my notes…\", \"what did that article I saved say about…\"."
argument-hint: '[question]'
---

# Ask my notes

Question: $ARGUMENTS (if empty, ask for the question).

1. Call `search_notes` with the question's key words; try a second phrasing if results are thin. `ask_library` can give a quick first answer across the library.
2. Read the most relevant notes with `get_note`, and `read_article` for saved pages.
3. Answer from those notes only. Name each note you used by its title.
4. If the notes don't cover it, say so plainly rather than filling gaps from general knowledge, then offer to research it.
5. Don't change anything.
