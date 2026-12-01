---
name: write-image-video-prompt
description: Write a prompt for an AI image or video tool, or make a picture, photo, reel or video look cinematic. Use when the user asks for an image prompt, a video prompt, a shot list, a photo or film look, a colour grade or palette, a lens, a camera move or lighting, or asks to improve a prompt they already have.
---

Use this skill when the user wants a prompt for an image or video model, or art direction for a picture, reel, cover, poster or short film. They do not need to name Director's Lookbook.

1. Call `deal_hand` with the user's scene or feeling in `feeling`, who or what is in the shot in `subject`, and the `job`: `photo` for a still, `video` or `reel` for moving pictures, `cover` for an album or poster, `drama` for a short drama ad. For video add `shots` (2 to 6) when they want a shot list. Pass `aspect` when they give a frame.
2. Read the hand against the scene. If one style does not fit (a daylight palette on a night scene, a typeface in the wrong script), call `find_styles` for that category and swap it before going on.
3. Call `brief` with the hand ids, the same `job`, `subject` and `aspect`, and `tool` set to the model they named (`midjourney`, `runway`, `kling`, or `any` when they named none or another model).
4. Lead the answer with the prompt block from `brief`, verbatim, in a code block. Then name each style in a line or two and share the `site_url` so they can see the styles with pictures.

Say "style" and "category" to the user, not card, suit, hand or deal. Use only style ids these tools return. Do not write the prompt from memory when the tools are available. The tools write prompts and do not generate the image or video; if the user wants the picture itself, give the prompt first and then use an image tool only if they ask.

If the user only asks what a named look is ("what does a pushed black-and-white film look like"), call `find_styles` and `show_card` instead of dealing.
