---
name: write-music-style-prompt
description: Write a music style prompt for an AI music tool, or pick a music style for a video, reel, ad or song idea. Use when the user asks for a style or genre prompt for a track, what music would suit a scene, or which sounds to exclude.
---

Use this skill when the user wants a style prompt for a music model, or a music style to go with a video, reel or ad. They do not need to name Director's Lookbook.

1. Call `deal_hand` with the user's description in `feeling` and `job` set to `song`. If they name a genre, keep their words in `feeling`; the tool pins a named genre.
2. Call `brief` with the returned id, `job` `song`, `tool` `suno`, and `vocals` set to `lyrics` or `instrumental` when they said which.
3. Give the STYLE block and the EXCLUDE block verbatim, each in its own code block, and say which goes in which field. Share the `site_url`.

Do not write lyrics unless the user asks for them; the tools return a style, not lyrics. Say "style" to the user, not card or hand. Use only style ids these tools return. To offer alternatives, call `find_styles` with `suit` `score`.
