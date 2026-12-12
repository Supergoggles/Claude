# Supergoggles

Supergoggles is a calm "capture anything" notebook. Links, articles, YouTube videos, notes, photos, voice notes, files and editable documents are read by AI, titled, summarised and filed into groups and topics. This plugin connects Claude to your Supergoggles notebook so you can search it, ask questions about what you've saved, save new things and keep it organised, all from a chat.

It uses the same connector as `https://supergoggles.ai/mcp`, so everything works exactly as it does there.

## What you can do

- **Ask your notes:** "What did that article I saved say about sleep?" Claude searches your notebook and names the notes it used.
- **Save things:** "Save this link to my Italy group", or "add these three books to my Reading list".
- **Make documents:** "Turn this plan into a Supergoggles document."
- **Organise:** move, rename, trash and restore notes; create and rename groups and topics. Claude only changes your notebook when you ask.

### Skills

| Skill | What it does |
| --- | --- |
| `supergoggles` | Teaches Claude how to use your notebook well (loads automatically) |
| `/weekly-digest` | What you saved this week, grouped by theme |
| `/tidy-inbox` | Suggests where each Inbox note should go, then files the ones you approve |
| `/research-and-save` | Researches a topic and saves the best 3–5 sources |
| `/ask-my-notes` | Answers a question from your saved notes, with sources |
| `/group-briefing` | Themes, key facts and open questions for one group |

## Setup

1. Sign in at [supergoggles.ai](https://supergoggles.ai) and open **Settings › Connections**.
2. Under **API key**, press **New key** and copy it (it starts with `sg_live_`).
3. Install the plugin from the Claude plugin directory, or in Claude Code run:

   ```
   /plugin install supergoggles --marketplace Supergoggles/Claude
   ```

4. Paste the key when asked. It is stored as a masked, sensitive setting and is never written into the plugin's files.

You can revoke the key in Supergoggles at any time.

## What the plugin sends and where

- It connects to one remote MCP server: `https://supergoggles.ai/mcp`, over HTTPS.
- Every request carries your API key as `Authorization: Bearer <key>`.
- Requests contain what you ask Claude to look up or save (search words, questions, note text, web addresses, group and topic names). Supergoggles reads saved links and processes notes with Google's Gemini API, as described in the [Privacy Policy](https://supergoggles.ai/privacy).
- The plugin runs no local code, installs no packages and has no hooks.

## Available tools

Search and read: `search_notes`, `get_note`, `read_article`, `ask_library`, `recent_notes`, `list_notes`, `list_inbox`, `list_groups`, `list_topics`, `library_overview`, `summarise_group`, `list_trash`.

Save and change (only when you ask): `add_note`, `add_notes`, `create_document`, `update_note`, `rename_note`, `move_note`, `trash_note`, `restore_note`, `create_group`, `rename_group`, `delete_group`, `create_topic`.

## Support

Email [support@supergoggles.ai](mailto:support@supergoggles.ai) or use [supergoggles.ai/contact](https://supergoggles.ai/contact). [Terms](https://supergoggles.ai/terms) · [Privacy](https://supergoggles.ai/privacy)

Supergoggles is an independent product and is not affiliated with or endorsed by Anthropic.

## License

MIT
