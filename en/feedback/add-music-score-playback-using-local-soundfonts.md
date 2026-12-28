---
title: Add music score playback using local soundfonts
description: >-
  The music score support via ABCJS was added in this ticket. However, one very
  important feature is still missing: score playback. ABCJS actually supports
  synthesized sound playback, it only needs a p…
published: true
date: '2026-12-28T16:18:38.502Z'
tags:
  - blocks
editor: markdown
dateCreated: '2026-12-28T11:29:35.607Z'
---

The music score support via ABCJS was added in [this ticket](https://docs.js.wiki/feedback/music-score-support). However, one very important feature is still missing: score playback. ABCJS actually supports [synthesized sound playback](https://docs.abcjs.net/audio/synthesized-sound.html), it only needs a place to load soundfonts from. Luckily, Wiki.js already has a file manager to host the soundfont files.

The application of the soundfont could be done in `block-music` arguments (it could be named "soundfont"). If it is present, Wiki.js would show the player, similar to one from [this documentation page](https://docs.abcjs.net/); when the soundfont argument is missing, no player would be shown.

PS. Thanks for implementing music score support. I was truly amazed by how quickly this feature was implemented.
