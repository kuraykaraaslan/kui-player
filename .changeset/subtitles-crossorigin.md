---
"@kuraykaraaslan/kui-player": patch
---

Subtitles served by the page itself no longer put `crossorigin="anonymous"` on the `<video>`, which blocked every video host that sends no `Access-Control-Allow-Origin`. The attribute is now set only when a WebVTT `<track>` comes from another origin, where browsers require it; SRT, ASS and `local` tracks, which the player fetches itself, never set it.

- Size budgets: the React subpath 43.1 → 43.3 kB (52.2 → 52.3 kB with every lazy chunk) and the embed script 59.8 → 59.9 kB gzipped.
