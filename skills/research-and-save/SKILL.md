---
name: research-and-save
description: "Researches a topic on the web and saves the best few sources to Supergoggles. Use when the user asks to research something and save it, find articles for their notebook, or \"find and save\" sources about a topic."
argument-hint: '[topic]'
---

# Research and save

Topic: $ARGUMENTS (if empty, ask what to research).

1. Call `search_notes` for the topic first so you know what is already saved, and skip sources that are already there.
2. Research the topic with web search. Prefer real articles, guides and write-ups over shop pages or listicles.
3. Pick the three to five best new sources. Give one sentence each on why it's worth reading.
4. Choose a fitting group from `list_groups`, or ask the user if none fits. Use a topic named after the kind of thing found (Reading, Places, Recipes).
5. Save them in one `add_notes` call with that group and topic.
6. Reply with where they went and one line per source. Use only addresses that search actually returned.
