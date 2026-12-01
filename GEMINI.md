# Director's Lookbook

Director's Lookbook is a free, read-only library of 840+ named looks: film stocks and mediums, camera shots and moves, lenses, lighting, colour palettes and grades, typefaces and music styles. The `directors-lookbook` server gives you six tools over it.

Use it when the user asks for a prompt for an image, video or music model, or for art direction: a photo or film look, a colour grade or palette, a lens, a camera move, lighting, a typeface for a poster or title, or a music style for a track. They do not need to name the Lookbook.

How to use it:

1. Call `deal_hand` with the scene or feeling and the `job` (`photo`, `video`, `reel`, `cover`, `song`, `site`, `game` or `drama`). It returns one matched style per category.
2. Check the styles against the scene. Swap any that do not fit with `find_styles`.
3. Call `brief` with the returned ids to get paste-ready prompt blocks. Set `tool` when the user names a model.
4. Lead the answer with the prompt block, verbatim, in a code block. Then name each style and share the `site_url`.

Say "style" and "category" to the user, not card, suit, hand or deal. Use only ids the tools return. The tools write prompts and do not generate the image, video or music.
