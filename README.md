# kui-player

[![npm](https://img.shields.io/npm/v/@kuraykaraaslan/kui-player.svg)](https://www.npmjs.com/package/@kuraykaraaslan/kui-player)
[![license](https://img.shields.io/npm/l/@kuraykaraaslan/kui-player.svg)](./LICENSE)

**A video player chrome you can put on any `<video>` element — including one your page already has.** One `<script>` tag dresses the videos a site already renders, without touching how they are delivered. Cast-first, zero-telemetry, ~20 kB.

It is not another general-purpose player framework. It is the controls layer: accessible, themeable through CSS custom properties, and mountable over a `<video>` that some other pipeline (progressive, hls.js, MSE, blob) is already feeding. Use it as a React component, as a vanilla engine, or as a skin over markup you do not control.

```html
<!-- every <video> on the page, dressed, no build step -->
<script src="https://cdn.jsdelivr.net/npm/@kuraykaraaslan/kui-player/dist/embed.js"
        data-auto="video" data-accent="#f97316"></script>
```

> **Status**: `0.1.0` — the first release with a stable API. Phases 0–5 of the
> [roadmap](./docs/phases) are done: it is tested, accessible, budgeted and dependency-free.
> Coming from `0.0.x`? See [Upgrading to 0.1.0](#upgrading-to-010).

---

## Features

- **Skin mode** — adopt a `<video>` the page already owns; the media pipeline is untouched
- **Zero external requests** — no telemetry, no fonts, no CDN icons, nothing in browser storage; [proven by a CI test](#privacy)
- **Cast as a real target** — queue, custom receiver, subtitle hand-off, and a position-preserving return to local playback
- **Native `<video>` core** — plus optional HLS/DASH adapters (see [Streaming formats](#streaming-formats))
- **Adaptive streaming** — bring your own `hls.js` / `dash.js`; the quality menu fills itself from the manifest and gains an **Auto** entry
- **Real audio-track switching** — element-level (Safari) or through the adapter
- **Picture-in-Picture** — button + `i` shortcut, hidden where unsupported
- **Touch gestures** — double-tap to skip, hold for 2×, drag to scrub or change volume
- **Fullscreen everywhere** — including iPhone Safari, which has no element fullscreen at all
- **Full control bar** — play/pause, seek, buffered indicator, volume, speed, fullscreen
- **Custom subtitle overlay** — WebVTT tracks rendered as a styled overlay with four font sizes
- **Quality + audio-track switching** via a nested settings panel
- **Speed control** — 0.25× → 2×
- **Google Cast** — Chromecast session handling with remote-player mirroring
- **Keyboard shortcuts** — space/`k`, `←`/`→` (±10s), `↑`/`↓` (volume), `m`, `f`, `Esc`
- **Auto-hiding controls** with controlled/uncontrolled visibility
- **Error surface** — a readable overlay with a retry button, plus backed-off automatic retries on network failures (never an endless spinner)
- **Position-preserving source switching** — quality changes keep time, play state, rate and volume
- **`playsInline`** by default, so iOS Safari plays in the page instead of its own fullscreen player
- **43 kB gzipped** React subpath, **60 kB** single-file embed, **19 kB** for the core without a user interface — budgets enforced in the build
- **No runtime dependencies at all**, no CSS framework, no icon font
- **Themed with CSS custom properties** — `--kui-accent` and friends, scoped to `.kui-player`
- **Bring your own icons** — `icons={{ play: <MyIcon /> }}`
- **Accessible by default** — full keyboard operation, focus trapping, a live region, AA contrast, axe-clean
- **Chapters, storyboards, playlists, live/DVR** and OS media controls
- **Six locales with RTL**, and localised durations
- **A local analytics API** — quartiles, rebuffers, startup time; measured here, sent nowhere
- **Zero runtime dependencies**
- Framework-agnostic core: Zustand vanilla store, no React imports below `react/`
- Strict TypeScript throughout, tested with Vitest + Playwright

---

## Skin mode — bring your own `<video>`

The differentiator, and the reason this library exists separately from the players it
sits next to: **kui-player can take over a `<video>` element it did not create.**

```html
<video id="clip" src="/media/talk.mp4" poster="/media/talk.jpg" controls></video>

<script src="https://cdn.jsdelivr.net/npm/@kuraykaraaslan/kui-player/dist/embed.js"
        data-auto="video"></script>
```

That is the whole integration: no markup changes, no build step, no re-encoding, no
change to how the media is delivered. The element keeps its source and its pipeline —
progressive, hls.js, MSE, blob — and only the controls change.

- Renders into a **shadow root**, so the host page's CSS cannot reach the controls and
  the controls cannot leak into the page.
- **Hides the element's own controls** while skinned and restores them exactly on unmount.
- Tracks the **visible player box**, not the raw element size, which is what keeps the
  overlay aligned inside letterboxed third-party players.
- Keeps skinning videos that appear later, for single-page apps.

From JavaScript, or from a bundler:

```js
const skins = kuiPlayer.skinAll("article video", { accent: "#f97316" });
skins.stop();   // every skin removed, native controls back
```

```ts
import { mountSkin, skinAll } from "@kuraykaraaslan/kui-player/skin";
```

Live streams work here too: `live`, `loadOnPlay`, `presence` and `sources` are skin options
(`data-live`, `data-presence-every-ms` / `data-presence-grace-ms` on the script tag), and
`kuiPlayer.setPagePresence({ everyMs, graceMs })` makes **one "Still watching?" for every
skinned video on the page**. See the [recipe](./recipes/skin-mode.md#live-streams-and-still-watching).

There is a [live demo](./skin.html), a [recipe](./recipes/skin-mode.md), and a
[WordPress plugin](./wordpress/kui-player) that applies it site-wide.

---

## Privacy

**The player makes no network request other than the media you point it at.** No
telemetry, no fonts, no CDN-hosted icons, no analytics, and nothing written to
`localStorage`, `sessionStorage` or cookies.

Google Cast is the single exception: enabling it loads Google's sender SDK from
`gstatic.com`. That is why `enableCast` defaults to **off** — you opt into the one
request the library can make.

Ads are a separate opt-in entry (`@kuraykaraaslan/kui-player/ads`, [recipes/ads.md](recipes/ads.md)); a player that does not import it never loads any ad code. That entry contacts the ad servers your tag points to — by nature of ads — and nothing else.

`translation` (off by default) is the second thing to know about: it uses the browser's
built-in `Translator`, so the translation runs on the device and the page sends the
subtitle text nowhere. The first time a language pair is used the *browser* may download
the language model; the player shows that progress and labels the result "Automatic
translation". Where the browser has no `Translator` (anything but desktop Chromium) the
option simply does not appear.

This is not a slogan. `tests/e2e/privacy.spec.ts` drives the player through playback,
the settings menu, subtitles and the About dialog while recording every request, and
fails if anything leaves the page's own origin. It runs in CI on every pull request.

---

## Casting

Cast is treated as a real playback target rather than a bolt-on:

```tsx
<VideoPlayer
  src={video.mp4}
  enableCast
  castQueue={[
    { src: episodeOne, title: "Episode 1", poster: posterOne },
    { src: episodeTwo, title: "Episode 2", poster: posterTwo, startTime: 30 },
  ]}
  castReceiverAppId="ABCD1234"
/>
```

- **Queues** — the receiver owns the playlist; the overlay shows the position and moves
  through it.
- **Custom receiver app id** — brand the TV side.
- **Subtitles follow the session** — track lists go with the media, and changing the
  subtitle while connected is sent to the receiver, not to a `<video>` nobody is watching.
- **Handoff back** — when the session ends, local playback resumes at the position the
  receiver reached, playing if it was playing.
- **Failure is visible** — a blocked SDK or a refused session surfaces as a message
  instead of a button that silently does nothing.

Everything Cast-related lives in a lazy chunk, so `enableCast={false}` (the default)
downloads none of it.

---

## Streaming formats

kui-player **bundles no streaming engine.** Progressive sources play natively; adaptive
formats work by handing the player an adapter around a library *you* install, so an app
that only serves MP4 pays nothing for HLS support.

| Source | Out of the box | With an adapter |
|---|---|---|
| MP4, WebM (progressive) | ✅ everywhere | — |
| HLS (`.m3u8`) | ✅ Safari / iOS only | ✅ everywhere with `hls.js` |
| DASH (`.mpd`) | ❌ nowhere | ✅ everywhere with `dash.js` |

```tsx
import Hls from "hls.js";                          // your dependency, not ours
import { createHlsAdapter } from "@kuraykaraaslan/kui-player";
import { VideoPlayer } from "@kuraykaraaslan/kui-player/react";

const adapters = [createHlsAdapter({ Hls })];  // build this once, outside render

<VideoPlayer src="https://example.com/stream.m3u8" adapters={adapters} />;
```

- An adapter is consulted per source: `.m3u8` goes to `hls.js`, `.mp4` stays native.
- Where the browser plays HLS itself (Safari, iOS) the adapter hands the URL straight
  to the element — hardware decoding and AirPlay keep working. Pass
  `createHlsAdapter({ Hls, preferNative: false })` to always use `hls.js` instead.
- **Renditions populate the quality menu automatically**, with an **Auto** entry that
  returns control to ABR (and shows which level it settled on). The `qualities` prop is
  only needed for consumer-driven source lists.
- Multi-language audio renditions appear under *Audio Language* and actually switch.
- Omit the `Hls` option to pick up a global `window.Hls` — the shape a `<script>` tag
  install leaves behind, which is what the demo in this repo uses.

DASH is identical:

```ts
import dashjs from "dashjs";
import { createDashAdapter } from "@kuraykaraaslan/kui-player";

const adapters = [createDashAdapter({ dashjs })];
```

Adapters are a plain interface (`MediaAdapter`) — `canPlay` / `attach` / `getQualities` /
`setQuality` / `detach` — so a custom engine (Shaka, a proprietary CDN SDK) plugs in the
same way. With the vanilla core, register one with `engine.use(adapter)` and load through
`engine.loadSource(url)`.

---

## Install

The package is not on npm yet. Build it from the source and add the folder to your project:

```bash
git clone https://github.com/kuraykaraaslan/kui-player.git
cd kui-player && pnpm install && pnpm build
cd ../your-app && pnpm add ../kui-player react react-dom
```

`react` and `react-dom` are **optional peerDependencies** — only required if you import from `@kuraykaraaslan/kui-player/react`. `zustand` ships as a direct dependency.

---

## Quick start — React

```tsx
import { VideoPlayer } from "@kuraykaraaslan/kui-player/react";

export default function App() {
  return (
    <div className="aspect-video w-full max-w-3xl">
      <VideoPlayer
        src="https://example.com/video.mp4"
        poster="https://example.com/poster.jpg"
        title="Big Buck Bunny"
        qualities={[
          { label: "1080p", value: "https://example.com/1080.mp4" },
          { label: "720p",  value: "https://example.com/720.mp4" },
        ]}
        subtitles={[
          { label: "English", srclang: "en", src: "/subs/en.vtt" },
          { label: "Türkçe",  srclang: "tr", src: "/subs/tr.vtt" },
        ]}
        enableCast
        autoHideControls
        onQualityChange={(value) => console.log("quality", value)}
        onCastStateChange={(state) => console.log("cast", state)}
      />
    </div>
  );
}
```

That is the whole setup: the player injects its own stylesheet on first render.

---

## Styling and theming

The player ships a **single scoped stylesheet**. Every rule lives under `.kui-player` and
every class is `kui-`-prefixed, so it cannot collide with your CSS, and it needs no
framework of its own — it works the same in a Tailwind app, a CSS-modules app, or an app
with no styling stack at all.

Theme it by setting custom properties on the player **or on any ancestor** — the
stylesheet reads the public tokens rather than redeclaring them, so an inherited value
actually wins:

```css
.my-player {
  --kui-accent: #e11d48;
  --kui-radius: 4px;
  --kui-control-size: 2.5rem;
  --kui-font: "Inter", system-ui, sans-serif;
}
```

```tsx
<VideoPlayer src={src} className="my-player" />
```

| Property | Default | Controls |
|---|---|---|
| `--kui-accent` | `#3b82f6` | progress fill, selected menu entries, active buttons |
| `--kui-bg` | `#000` | the letterbox behind the video |
| `--kui-surface` | `rgba(0,0,0,.9)` | settings panel |
| `--kui-surface-raised` | `#16181d` | About dialog |
| `--kui-text` / `--kui-text-muted` / `--kui-text-faint` | white ramp | typography |
| `--kui-border` | `rgba(255,255,255,.12)` | panel borders |
| `--kui-radius` / `--kui-radius-sm` | `12px` / `6px` | corner rounding |
| `--kui-control-size` / `--kui-control-size-primary` | `2rem` / `2.25rem` | button hit areas |
| `--kui-icon-size` | `0.875rem` | icon scale |
| `--kui-font` / `--kui-font-size` | `inherit` / `0.875rem` | typography |
| `--kui-scrim` | gradient | the fade behind the controls |
| `--kui-focus` | `#fff` | focus ring |

In skin mode the same tokens are set through the `accent` option or `data-accent`.

**Where the CSS comes from.** `<VideoPlayer>` injects it once per document, before first
paint, and repeated players share the one `<style>` element. If you would rather link it
yourself — a strict CSP, or to keep the head under your control — import the stylesheet
and turn injection off:

```tsx
import "@kuraykaraaslan/kui-player/styles.css";

<VideoPlayer src={src} injectStyles={false} />;
```

`PLAYER_CSS` is also exported as a string for inlining, and `injectPlayerStyles(root)`
takes a `ShadowRoot` if you are mounting inside one.

**Icons** are inline SVG (about a kilobyte for the whole set). Replace any of them:

```tsx
<VideoPlayer src={src} icons={{ play: <MyPlay />, pause: <MyPause /> }} />
```

---

## Next.js App Router

The React subpath is a **client boundary**: `@kuraykaraaslan/kui-player/react` is published
with a `"use client"` banner, so `<VideoPlayer>` can be rendered directly from a server
component without a wrapper of your own.

```tsx
// app/watch/page.tsx — a server component, no "use client" needed here
import { VideoPlayer } from "@kuraykaraaslan/kui-player/react";

export default function Page() {
  return <VideoPlayer src="https://example.com/video.mp4" title="Big Buck Bunny" />;
}
```

Optionally link the stylesheet from the root layout:

```tsx
// app/layout.tsx
import "@kuraykaraaslan/kui-player/styles.css";   // optional, see Styling and theming
```

Injecting styles from the client (the default) means server-rendered markup paints
unstyled for one frame; linking the stylesheet in the root layout and passing
`injectStyles={false}` avoids that.

The vanilla core (`@kuraykaraaslan/kui-player`) is SSR-safe on its own: constructing a
`VideoPlayerEngine` touches no browser global. `document` is only read from `attach()`,
`toggleFullscreen()` and the event handlers they install — all of which run after mount.

---

## Quick start — vanilla TypeScript

The `VideoPlayerEngine` attaches to any `HTMLVideoElement` and drives a Zustand vanilla store — no React dependency, mirroring the role of the `Viewer` class in [`@kuraykaraaslan/kui-viewer`](https://www.npmjs.com/package/@kuraykaraaslan/kui-viewer).

```ts
import { VideoPlayerEngine } from "@kuraykaraaslan/kui-player";

const video = document.querySelector("video")!;
const engine = new VideoPlayerEngine({ startMuted: true, autoHideControls: true });

engine.attach(video);

engine.togglePlay();
engine.seekBy(10);        // +10s
engine.setVolume(0.5);
engine.setSpeed(1.5);

// swap the source without losing the viewer's place (time, play state, rate, volume)
engine.switchSource("https://example.com/720.mp4");

// recover from a failed load — clears the error and reloads at the same position
engine.retry();

// adaptive streaming: register an adapter, then load through the engine
engine.use(createHlsAdapter({ Hls }));
await engine.loadSource("https://example.com/stream.m3u8");
engine.selectQuality("auto");   // or a level index, as a string
engine.setAudioTrack(1);

void engine.togglePictureInPicture();
engine.toggleFullscreen(containerElement);   // falls back to emulated fullscreen

// subscribe to reactive state (currentTime, duration, buffered, playing, …)
const unsub = engine.store.subscribe((s) => console.log(s.currentTime, s.duration));

engine.dispose();         // detaches listeners
unsub();
```

---

## Keyboard shortcuts

Active while the player container is focused:

| Key | Action |
|---|---|
| `Space` / `k` | play / pause |
| `←` / `→`, `j` / `l` | seek ∓10s |
| `↑` / `↓` | volume ±10% |
| `m` | mute / unmute |
| `f` | toggle fullscreen |
| `i` | Picture-in-Picture |
| `c` | subtitles on / off (when tracks exist) |
| `0`–`9` | jump to 0–90 % of the video |
| `,` / `.` | previous / next frame (only while paused; assumes 30 fps) |
| `<` / `>` | slower / faster |
| `Home` / `End` | start / end |
| `?` | open the shortcut list |
| `s` | skip the intro / recap chapter you are in |
| `[` / `]` | previous / next chapter (`[` restarts the chapter when more than 3 s in) |
| `g` / `h` | subtitles earlier / later by 0.1 s (a brief indicator shows the delay; *Reset* is in the Subtitles menu). Remembered per source with `persist` |
| `Shift`+`I` | technical info panel (resolution, bitrate, buffer, dropped frames, stalls; copyable) |
| `Esc` | close the settings panel, or leave emulated fullscreen |

Keys never fire with `Ctrl`/`Meta`/`Alt` held, nor while a slider or text field has focus.
Remap or disable them with the `shortcuts` prop — a key or list of keys replaces that
action's defaults, `false` turns it off, and `shortcuts={false}` disables all:

```tsx
<VideoPlayer src={src} shortcuts={{ seekForward: 'n', captions: false }} />
```

---

## Touch gestures

Active on touch input only — mouse and pen keep the desktop behaviour.

| Gesture | Action |
|---|---|
| Single tap | show / hide the controls (never pause — the most misfired control on a phone) |
| Double tap, left / right half | seek ∓10s, with a directional hint |
| Press and hold | play at 2× until released |
| Drag horizontally | scrub, with a live time preview |
| Drag vertically, right half | volume |
| Drag vertically, left half | dim the picture (opt in with `gestures={{ verticalBrightness: true }}`) |

Turn the lot off with `gestures={false}`, or tune individually:

```tsx
<VideoPlayer src={src} gestures={{ seekStep: 15, longPressRate: 3, horizontalScrub: false }} />
```

The seek bar keeps a 44px touch target regardless of how thin it looks.

---

## Fullscreen

`toggleFullscreen` walks a capability chain: the standard element API →
`webkitRequestFullscreen` → an **emulated** fullscreen container. That last step matters
on iPhone Safari, which implements element fullscreen nowhere — the only native option
there is the OS video player, which replaces our chrome entirely. Emulated fullscreen
keeps the controls, subtitles and settings panel; `Esc` leaves it.

Pass `preferNativeIosFullscreen` to prefer the OS player on iOS instead, or
`autoFullscreenOnLandscape` to go fullscreen when a phone is rotated while playing.

---

## API — `<VideoPlayer />`

| Prop | Type | Notes |
|---|---|---|
| `src` | `string \| VideoSource \| (string \| VideoSource)[]` | required |
| `poster` / `title` | `string` | poster image / overlay title |
| `autoPlay` / `loop` / `startMuted` | `boolean` | native playback flags |
| `playsInline` | `boolean` | defaults to `true`; `false` hands iOS Safari its native fullscreen player |
| `adapters` | `MediaAdapter[]` | HLS/DASH adapters — see [Streaming formats](#streaming-formats) |
| `qualities` | `QualityOption[]` | switchable sources (ignored once an adapter reports renditions) |
| `sources` / `preferAlternateInFullscreen` / `onSourceChange` | `AlternateSource[]` (`{ label, src }`) / `boolean` / `(index, source) => void` | several addresses for one stream (say *Standard* and *High*) listed in the quality menu; the first is the default. With `preferAlternateInFullscreen` the second plays in fullscreen and the first in the card, until the viewer picks one by hand. Replaces `src`. See [recipes/live-streams.md](recipes/live-streams.md) |
| `loadOnPlay` | `boolean` | default `false`. An HLS (adapter-managed) source is not attached and no playlist or segment is requested until the first Play (button, `engine.play()`); `autoPlay` loads at once. Other sources are unaffected. Works with `sources`, `live` and `presence`: a player that never started asks nothing and loads nothing, hidden or not |
| `live` | `boolean \| { dvr?, stopWhenHidden?, reauth?, credentials? }` | live behaviour. Live is detected from the playlist (no `EXT-X-ENDLIST`); `true` / an object also says so up front. A live HLS source gets small-tile defaults in the hls.js adapter (`startLevel: 0`, `capLevelToPlayerSize: true`; from the start with the hint, from the first playlist without it; the adapter's `config` wins). A live stream shows a LIVE badge and **no seek bar** (`dvr: true` keeps one), stops loading when scrolled out of view or in a hidden tab and resumes at the live edge (`stopWhenHidden`), and on a 401 / 403 / 404 or a network error reloads the original URL once, then backs off, then shows Retry (`reauth`: `false` or `{ maxAttempts?, baseDelayMs?, maxDelayMs? }`). `false` turns it all off. See [recipes/live-streams.md](recipes/live-streams.md) |
| `presence` | `{ everyMs, graceMs } \| PresenceGroup \| false` | "Still watching?" after `everyMs` of playback; with no answer within `graceMs` playback and loading stop (*Paused to save data* + Play). Inside a `<PresenceGroupProvider>` every player shares one timer and one page-level prompt — nine tiles ask once |
| `defaultQuality` | `string` | initial quality `value` |
| `subtitles` | `SubtitleTrack[]` | WebVTT tracks |
| `audioTracks` | `AudioTrackOption[]` | selectable audio tracks |
| `onQualityChange` / `onAudioTrackChange` | callbacks | switch handlers |
| `controlsVisible` | `boolean` | controlled visibility |
| `autoHideControls` | `boolean` | hide after 3s while playing |
| `onControlsVisibilityChange` | `(visible) => void` | visibility callback |
| `chapters` | `string \| Chapter[]` | WebVTT chapters file, or the chapters themselves |
| `thumbnails` | `string` | WebVTT storyboard for seek previews |
| `playlist` / `playlistIndex` / `onPlaylistIndexChange` / `playlistCountdown` | — | play through a list |
| `persist` | `boolean \| PersistOptions` | remember position and preferences; **off by default** |
| `watermark` | `{ text, opacity?, intervalMs?, pauseOnTamper? }` | visible moving text mark (user id / e-mail), kept in fullscreen. Deters leaks; cannot stop screen recording |
| *(dual subtitles)* | settings → Subtitles | pick a first language, then a *Second language*: two lines at once, each on its own timing (the second is drawn above, one size smaller, tinted with `--kui-subtitle-secondary`). Remembered with `persist`. Cast shows the primary track only |
| `seekLockInAds` | `boolean` | ignore seeking while inside a stream-marked (SSAI) ad break. Breaks are always marked yellow on the seek bar and reported as `adbreak:start` / `adbreak:end` (hls.js adapter: playlist tags and in-band ID3 text frames; native Safari HLS via `metadata` text-track cues. ID3 and Safari paths are tested with mocks only, not against real streams) |
| `audioDescription` | `boolean` | start with audio description on when the stream has a description track (HLS `describes-video`, DASH `Role=description`, Safari `descriptions`). Settings shows an *Audio description* switch only then; the choice is remembered with `persist`. Producing the description audio is up to you |
| `signLanguage` | `{ src, corner?, maxDrift? }` | a second (interpreter) video docked in a corner, muted, kept on the main video's timeline: same position and rate, held while the main video pauses or buffers, re-aligned when it drifts past `maxDrift` (default 0.3 s). Both videos must share a timeline |
| `documentPictureInPicture` | `boolean` | the PiP button opens a small always-on-top window holding the **whole player, controls included** (Chromium's Document PiP); the same `<video>` is moved, so playback carries on, and it returns to the page when the window closes. Falls back to the plain video PiP where the API is missing. Off by default. Caveats: with this on, the player is rendered on the client only (not in server-rendered HTML); the mini player stands down while the window is open |
| `translation` | `{ targets: string[] }` | offer on-device translation of the chosen subtitle track into these languages (BCP-47), shown as the second line and labelled *Automatic translation*. Needs the browser's `Translator` (desktop Chromium, experimental); nothing is offered elsewhere. The translated cue is cached; a language model may be downloaded by the browser on first use |
| `frameTools` | `boolean \| { fps?, dropFrame?, loop? }` | review tools, loaded on demand: SMPTE timecode (drop-frame optional) and frame number that follow the presented frame (`requestVideoFrameCallback`), a go-to-timecode box and a separate go-to-frame-number box, copy timecode, exact `,` / `.` frame stepping at the real frame rate (measured and snapped to a standard rate when `fps` is omitted), and an **A-B loop**: `a` marks A, then B, then clears; repeat count; the playback speed you chose for a range is remembered; the range is drawn on the seek bar |
| *(subtitle editor)* | Subtitles menu → *Edit subtitles* | edit each line's text and start/end time, add a line at the playhead, delete lines, then **use** the result right away (it becomes a new selected track; the original stays) or **download** it as SRT / WebVTT. Times are validated, not guessed. Stays on the device. Very long tracks (thousands of lines) render every row: no virtualisation yet |
| *(subtitle tools)* | Subtitles menu, drag-and-drop | **Search subtitles** finds a line by its text and seeks to it (delay included); drop a `.srt` / `.vtt` / `.ass` file on the player to add it, select it and show it right away (kept in memory only, never uploaded) |
| `audioOnly` / `waveform` | `boolean` / `string \| number[]` | podcast layout: big artwork (`poster`), controls always up, the video element plays but is not drawn, and a **Transcript** button lists the subtitle track (current line marked, click to seek). `waveform` draws the seek bar as a waveform — pass peaks (array, wavesurfer or BBC `audiowaveform` JSON by URL) or `'decode'` to compute it in the browser (downloads and decodes the whole file; capped at 60 MB). The slider stays the accessible control. Mirrored in right-to-left locales. Make the peaks file ahead of time with `scripts/peaks.mjs` (repo-only, not in the npm package: [recipe](https://github.com/kuraykaraaslan/kui-player/blob/main/recipes/waveform-peaks.md)) |
| `learning` | `boolean \| { onProgress? }` | **study mode**: a *Notes* button with timestamped notes (stamped when you start typing, click to seek, export Markdown / JSON / copy) and a map of what was **actually watched** (also drawn as a thin strip under the seek bar; continuous playback only — skipping ahead does not count; fast-forward beyond 4× does not count either). `onProgress(percent)` is your hook for an LMS. Notes and progress persist across visits only with `persist`; without it the panel says they live until the page closes. xAPI/SCORM themselves are not included |
| `offline` | `boolean \| { cacheName? }` | **prototype.** Settings gets *Offline viewing*: download the current file into Cache Storage (progress, cancel, remove, storage-full and failure states); next load plays the saved copy from a `blob:` URL. **Whole progressive files only** (MP4/WebM/MP3…, held in memory when played): not HLS/DASH and not DRM-protected content, which would need a service worker on your origin and persistent licenses. Off by default |
| *(ads)* | `import { AdsOverlay } from '@kuraykaraaslan/kui-player/ads'` | **separate, optional entry (~6.7 kB):** VAST 3/4 and VMAP pre/mid/post-rolls plus image non-linear overlays (no HTML/iframe creatives) with skip, click-through and tracking, no ad SDK; fails soft to the content. Put it in `slots={{ top: <AdsOverlay vmap="…" /> }}`. See [recipes/ads.md](recipes/ads.md) |
| `miniPlayer` | `boolean \| { corner?, touch? }` | float the player into a corner while it **plays** and is scrolled out of view (same `<video>` node, playback is not interrupted); buttons: play/pause, back to the video, close (pauses). Drag it by the handle on its top edge (mouse, touch or pen) and it snaps to the nearest corner on release; with the handle focused, the arrow keys step it to the neighbouring corner. Off by default; off on touch devices unless `touch: true` |
| `VideoPlayerFacade` | `import … from '@kuraykaraaslan/kui-player/facade'` | poster + play button, ~1 kB; the player loads on click. See [recipes/facade.md](recipes/facade.md) |
| `skipSegments` | `boolean \| { autoSkip? }` | "Skip intro / recap" button for chapters of that kind (default on); `autoSkip` skips unasked. Chapters get a `kind` (`intro` `recap` `credits`), or it is guessed from the title ("Intro", "Recap", "Credits"…) |
| `shortcuts` | `{ [action]: key \| key[] \| false } \| false` | remap or disable keyboard shortcuts |
| `share` | `boolean \| { param?, onShare? }` | start at `?t=90` / `#t=1m30s` and show a "Share from here" button; **off by default** |
| `mediaSession` | `boolean` | OS media controls, default `true` |
| `locale` | `PartialDictionary` | see [Languages](#languages) |
| `theme` | `'minimal' \| 'broadcast' \| 'cinema'` | token presets |
| `slots` | `PlayerSlots` | your nodes inside the chrome |
| `enableCast` | `boolean` | defaults to **`false`** — enabling it loads Google's Cast SDK from gstatic.com |
| `castQueue` | `CastQueueItem[]` | cast a playlist; the receiver owns the queue |
| `castReceiverAppId` | `string` | custom receiver application id |
| `enablePictureInPicture` | `boolean` | defaults to `true`; the button hides itself where PiP is unsupported |
| `hideAbout` | `boolean` | leaves the *About* entry out of the settings menu, so its dialog (author, website) can never open: for white-label products. Left out: the [`configurePlayer`](#library-wide-defaults) default, else `false`. Skin mode: `hideAbout`, `<kui-player hide-about>`, `data-hide-about` on the script tag |
| `gestures` | `boolean \| GestureOptions` | touch gestures, see [Touch gestures](#touch-gestures) |
| `autoFullscreenOnLandscape` | `boolean` | fullscreen when a phone rotates while playing |
| `preferNativeIosFullscreen` | `boolean` | use the iOS OS player instead of emulated fullscreen |
| `onCastStateChange` | `(state: CastState) => void` | cast lifecycle |
| `className` | `string` | root element class |
| `icons` | `IconOverrides` | replace any built-in glyph |
| `injectStyles` | `boolean` | defaults to `true`; `false` if you link `styles.css` yourself |

### Library-wide defaults

Set an option once for every player on the page instead of on each one:

```ts
import { configurePlayer } from "@kuraykaraaslan/kui-player";

configurePlayer({ hideAbout: true });   // once, at start-up, before the first player
```

A player's own option still wins (`<VideoPlayer hideAbout={false}>`, `<kui-player hide-about="false">`),
so the order is: the player's option, else the configured default, else the built-in default.
React, the facade, skin mode, `<kui-player>`, the Vue and Svelte wrappers and the embed script all read
it (the embed bundle has it as `kuiPlayer.configurePlayer(...)`); the defaults live on `globalThis`, so
two copies of the library on one page agree. `playerDefaults()` returns what is set.
`PlayerDefaults` is the library's configuration standard and starts with `hideAbout`; more keys will follow.

---

## Error handling

Any fatal `MediaError` is mirrored into the store as `error: PlayerError | null` and
rendered as an overlay with a **Try again** button. Network errors (`MEDIA_ERR_NETWORK`)
also retry on their own with exponential backoff — up to three attempts, 500 ms / 1 s / 2 s —
before the overlay stops offering to keep trying on its own. A retry reloads the element and
returns to the position playback stopped at.

```ts
engine.store.subscribe((s) => {
  if (s.error) console.warn(s.error.name, s.error.message);
});
```

---

## Exports

| Specifier | Contents |
|---|---|
| `@kuraykaraaslan/kui-player` | Vanilla core: `VideoPlayerEngine`, `createVideoPlayerStore`, `createHlsAdapter`, `createDashAdapter`, `formatTime`, `configurePlayer` / `playerDefaults` (library-wide defaults, also on the React, skin, Vue and Svelte entries), constants (`SPEEDS`, `SUBTITLE_SIZES`), and all types |
| `@kuraykaraaslan/kui-player/react` | React `<VideoPlayer />`, hooks (`useVideoPlayerEngine`, `useVideoPlayerStore`, `useTouchGestures`), `Icon`/`IconProvider`, `PLAYER_CSS` |
| `@kuraykaraaslan/kui-player/skin` | `mountSkin`, `skinAll`, `defineKuiPlayer`, and the page-level presence group: `setPagePresence`, `getPagePresence`, `createPagePresenceGroup`, `mountPresencePrompt`, `createPresenceGroup` — skin mode and the custom element |
| `@kuraykaraaslan/kui-player/locales` | `tr`, `de`, `es`, `fr`, `ar` |
| `@kuraykaraaslan/kui-player/wrappers/vue` | `<KuiPlayer>` for Vue 3, `<PresenceGroupProvider>`, `usePresenceGroup`, `createPresenceGroup`, `setPagePresence` — [live-stream props and events](wrappers/README.md) |
| `@kuraykaraaslan/kui-player/wrappers/svelte` | the `kuiPlayer` action for Svelte 5, `providePresenceGroup`, `getPresenceGroup`, `setPresenceGroup`, `createPresenceGroup`, `setPagePresence` |
| `@kuraykaraaslan/kui-player/styles.css` | The player stylesheet, if you would rather link it than let the component inject it |
| `dist/embed.js` | The single-script build: installs `window.kuiPlayer` and auto-starts from `data-*` attributes |

---

## Beyond playback

| Feature | Prop | Notes |
|---|---|---|
| **Chapters** | `chapters` | A WebVTT `chapters` file or an array. Segments the seek bar, names the section under the cursor, and adds a jump list to the menu |
| **Seek previews** | `thumbnails` | A WebVTT storyboard, sprite sheets (`#xywh=`) included |
| **Playlists** | `playlist` | Advances at the end with an "up next" card the viewer can cancel; `playlistCountdown={0}` skips the wait |
| **Live streams** | `live` | Detected from the source (an HLS playlist without `EXT-X-ENDLIST`). The clock becomes a LIVE badge — red at the edge, grey behind it, click to catch up — with no seek bar (`live={{ dvr: true }}` brings back a bar over the DVR window). Reloads a session that ended (401 / 403 / 404), reconnects after network errors, stops loading while scrolled away or in a hidden tab. [Recipe](recipes/live-streams.md) |
| **Presence check** | `presence`, `<PresenceGroupProvider>` (React, Vue), `providePresenceGroup()` (Svelte), `setPagePresence()` (skin mode) | "Still watching?" after a stretch of playback, then stop playing and loading. One timer and one prompt for any number of players on a page. A cost guard for streams that cost something to keep running |
| **Alternate sources** | `sources` | "Standard" / "High" in the quality menu; `preferAlternateInFullscreen` picks High on the big screen |
| **Resume and preferences** | `persist` | **Off by default.** Volume, speed, subtitle language and size are remembered across sources; position is offered, never forced |
| **OS media controls** | `mediaSession` | Lock screen, media keys, notification shade. On by default; no network involved |
| **AirPlay** | — | The button appears only once Safari reports a target |
| **SRT and ASS subtitles** | `subtitles` | Fetched and timed by the player, since browsers load neither. Parsers arrive with the file |
| **Caption styling** | — | Colour, background opacity, edge style and font, per CVAA expectations |
| **Themes** | `theme` | `minimal`, `broadcast`, `cinema`, or your own tokens |
| **Slots** | `slots` | Your nodes at `top`, `aboveControls`, `controlsStart`, `controlsEnd` |

---

## Analytics without telemetry

Everything a QoE pipeline wants is measured locally and handed to you. Nothing
leaves the page unless you send it.

```ts
engine.on('ready', ({ startupMs, timeToFirstFrameMs }) => report(…));
engine.on('stall', ({ count, durationMs, totalMs }) => report(…));
engine.on('quartile', ({ percent }) => report(…));   // 25 / 50 / 75 / 100
engine.on('error', (error) => report(error.name));
```

Also emitted: `play`, `pause`, `seeking`, `seeked`, `ratechange`, `volumechange`,
`qualitychange`, `audiotrackchange`, `sourcechange` and `complete`. Every
subscription returns an unsubscribe function, and a listener that throws cannot
break playback.

---

## Languages

```tsx
import { tr } from "@kuraykaraaslan/kui-player/locales";

<VideoPlayer src={src} locale={tr} />;
```

Bundled: **English, Turkish, German, Spanish, French and Arabic** — the whole set
is 11.3 kB gzipped and lives in its own entry point, so a player left in English
carries none of it. A partial dictionary is fine; anything it omits falls back to
English:

```tsx
<VideoPlayer src={src} locale={{ play: "Spielen", dir: "ltr" }} />
```

`dir: 'rtl'` mirrors the control row, the menus and the seek bar, and durations
are rendered in the locale's numbering system.

---

## Accessibility

The player is operable without a mouse and audible without a screen.

- **Every control is reachable by `Tab`** and shows a visible focus ring. While
  focus is inside the player the controls never auto-hide — tabbing to a faded-out
  button is a bug, not a feature.
- **The seek bar is a real slider**: `←`/`→` nudge by 5 s, `PageUp`/`PageDown` by
  10 %, `Home`/`End` jump to the ends, and it announces its position as
  *"2:14 of 4:20"* rather than a meaningless percentage.
- **The settings menu and the About dialog trap focus**, close on `Esc`, and hand
  focus back to the control that opened them.
- **A polite live region** announces what a sighted viewer can see: playing,
  paused, muted, quality, subtitle and audio-track changes, fullscreen, PiP,
  Cast, and errors. The clock is deliberately *not* announced.
- **Contrast** across the chrome meets WCAG AA (4.5:1), including the subtitle
  overlay and the muted text ramps.
- **`prefers-reduced-motion`** collapses the transitions and slows the spinner.

`pnpm test` runs an axe-core scan over the player at rest, with the menu open,
with the dialog open and in its error state; all four must come back clean.

---

## Bundle size

Budgets are enforced by `pnpm size` (and in CI); a build that busts one fails.

| Bundle | gzip | budget |
|---|---|---|
| `dist/index.js` — vanilla core | 19.2 kB | 19.3 kB |
| `dist/react/*` — React subpath, first load | 43.2 kB | 43.3 kB |
| …plus every lazy chunk | 52.3 kB | 52.3 kB |
| `dist/embed.js` — single-file embed | 59.8 kB | 59.9 kB |
| `dist/skin/*` — skin mode for bundlers | 43.9 kB | 44 kB |
| `dist/locales/index.js` — all six languages | 11.3 kB | 11.4 kB |
| `dist/styles.css` | 7.8 kB | 7.8 kB |

Four things are deliberately **not** in the first load, each a separate chunk:

| Chunk | Downloaded when |
|---|---|
| Settings panel | the viewer opens the menu |
| About dialog | the viewer opens it from the menu |
| Google Cast | `enableCast` is on — never with `enableCast={false}` |
| Touch gestures | the device reports a coarse pointer |

So a desktop player with Cast off ships neither the Cast SDK plumbing nor the gesture
engine, and a phone loads the gestures right after first paint.

The single-file embed renders with [Preact](https://preactjs.com/) through `preact/compat`
— react-dom alone is more than the entire size budget for a set of video controls. This
applies to `dist/embed.js` only; the React subpath uses your React.

---

## Stack

- [React](https://react.dev/) 18 / 19 (optional peer, only for the `/react` subpath)
- [Google Cast Web SDK](https://developers.google.com/cast/docs/web_sender) (Chromecast, loaded by the page only when you enable Cast)
- Everything else — the store, icons, styles, parsers, class-name helper — is in-tree

> **No runtime dependencies.** The store is about sixty lines of `getState` /
> `setState` / `subscribe`, bound to React with `useSyncExternalStore`. It keeps the
> shape zustand had, so `engine.store` still works the way it always did — there is
> simply nothing left in `dependencies` to install, audit or deduplicate.

---

## Upgrading to 0.1.0

`0.0.x` was pre-release; these are the breaking changes on the way to `0.1.0`.

| Change | Migration |
|---|---|
| The player ships its own scoped stylesheet instead of Tailwind output | Importing `styles.css` is now optional. Remove it, or keep it and pass `injectStyles={false}`. Any CSS you wrote against the old utility classes must move to the `--kui-*` custom properties |
| FontAwesome is gone | Nothing to do unless you relied on the icon markup; swap glyphs with the `icons` prop |
| `clsx` and `tailwind-merge` are no longer dependencies | Remove them if you installed them for this package |
| Store field `seekHoverX` (pixels) → `seekHoverRatio` (0–1) | Only affects code reading the store directly; multiply by the bar width if you need pixels |
| `useTouchGestures` is no longer exported from `/react` | It is loaded internally on touch devices; there is no supported way to call it directly |
| Adapters (`createHlsAdapter`, `createDashAdapter`) are exported from the package root, not `/react` | `import { createHlsAdapter } from "@kuraykaraaslan/kui-player"` |
| `audioTracks` no longer needs a prop to work | Tracks are discovered from the element or the adapter; the prop is a fallback for sources that expose none |
| `enableCast` now defaults to `false` | Pass `enableCast` explicitly. The default keeps the zero-external-request guarantee intact |
| The embed's global is `window.kuiPlayer` | `window.__tepegozVideoPlayer` still points at the same object, but is deprecated |

New since `0.0.2`: HLS/DASH adapters, real audio-track switching, Picture-in-Picture,
touch gestures, iOS fullscreen, an error surface with retry, and the accessibility work
above.

---

## For AI assistants

[`llms.txt`](./llms.txt) and [`llms-full.txt`](./llms-full.txt) describe the whole API
surface in one fetch, and the [recipes](./recipes) are copy-pasteable integrations for
Next.js, Vite, hls.js, skin mode and WordPress. Both are served as plain files from the
demo deployment, alongside the markdown docs.

---

## Development

```bash
pnpm install
pnpm dev            # Vite playground at http://localhost:5173
pnpm build          # JS + .d.ts + styles.css + embed → dist/
pnpm test           # unit + component tests (Vitest, jsdom, axe-core)
pnpm test:e2e       # Playwright, against tests/e2e/app
pnpm size           # enforce the gzip budgets in package.json
pnpm lint           # ESLint
pnpm typecheck      # tsc --noEmit against the library config
pnpm check:package  # publint + arethetypeswrong on the packed tarball
pnpm check:release  # build, then prove the built package loads and fits its budgets
```

CI runs all of the above on every pull request, plus the end-to-end suite across
Chromium, Firefox, WebKit and a mobile emulation. See
[CONTRIBUTING.md](./CONTRIBUTING.md).

---

## Project layout

- `modules/` — vanilla core (engine, store, adapters, format, constants, types). No React imports.
- `react/` — React subpath: `<VideoPlayer />`, control parts, settings panels, and hooks (cast, subtitle cues, keyboard, touch gestures).
- `libs/` — cross-cutting utilities (`cn()`).
- `react/icons/` — the inline SVG icon set (and the override mechanism).
- `react/styles/` — `player.css`, the one stylesheet, plus its injection helpers.
- `src/` — Vite dev playground (not bundled into the published package).
- `tests/` — unit and component tests, plus the end-to-end harness in `tests/e2e/app`.
- `embed/` — skin mode: `mountSkin`, `skinAll`, and the single-script bundle entry.
- `recipes/` — copy-pasteable integrations, also served from the demo.
- `wordpress/` — the WordPress plugin that applies skin mode site-wide.
- `scripts/` — build helpers (`build-css.mjs`, `check-size.mjs`).
- `docs/phases/` — the roadmap: what is built, what is next, and why.

---

## License

[Apache-2.0](./LICENSE) © 2026 Kuray Karaaslan
