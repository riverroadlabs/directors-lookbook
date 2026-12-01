# Director's Lookbook for Claude Code

A Claude Code plugin from River Road Labs. It connects Claude to Director's Lookbook, a free library of 840+ named looks: film stocks and mediums, camera shots and moves, lenses, lighting, colour palettes and grades, typefaces and music styles.

Describe a scene or a feeling. Claude deals a matched look, then writes it out as paste-ready prompts for an image, video or music model, with the clashes checked.

## Install

```
/plugin marketplace add riverroadlabs/directors-lookbook
/plugin install directors-lookbook@riverroadlabs
```

## What you get

- **The Lookbook connector.** Six read-only tools: search named styles, deal a matched look, write prompt blocks, show one style, list the categories, check a set for clashes. No account or key.
- **Two skills.** `write-image-video-prompt` and `write-music-style-prompt` tell Claude when to reach for the Lookbook and how to lay out the answer.

## Try it

- "Write me an image prompt for a rainy cafe at night."
- "Give me a look and a three-shot list for a 15 second reel about a bakery."
- "What music style would suit a moody perfume ad? Give me the style and exclude lines."

## Links

- Every look with pictures: https://directorslookbook.app
- The connector: https://directorslookbook.app/mcp/
- Privacy: https://directorslookbook.app/privacy/

The plugin sends your request text to the Lookbook server to pick the looks. Request content is not stored; only anonymous daily counts of which tools are called.

Made by River Road Labs. Questions: hello@riverroadlabs.app
