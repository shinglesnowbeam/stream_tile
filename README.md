# stream tile

*日本語版: [README.ja.md](README.ja.md)*

A single-file web page that shows Twitch and YouTube live streams as a grid of
still thumbnails. Open `stream_tile.html` in a browser — no server, no build, no
install. By default nothing is played back, so bandwidth and CPU stay low. Your
channel list and settings are kept in the browser's localStorage.

## Quick start

Paste channels into the text box and press **Show**. Separate entries with
spaces, newlines or commas.

| Source | Accepted input |
| --- | --- |
| Twitch | `twitch` · `https://www.twitch.tv/twitch` · `multitwitch.tv/aaa/bbb/ccc` |
| YouTube channel | `@YouTube` · `youtube.com/@YouTube` · `UCBR8-60-B28hp2BmDPdntcQ` |
| YouTube video | `youtu.be/<11-char id>` · `youtube.com/watch?v=<11-char id>` |
| Force a platform | `tw:<name>` · `ytc:UC…` |

Twitch needs no credentials. What YouTube shows depends on the API key (below).

## YouTube needs an API key

Without a key, the only thing that works is the cover image of tiles entered as a
video ID. Everything else is unavailable.

| Feature | No key | With key |
| --- | --- | --- |
| Channel entries (`@handle` / `UC…`) | nothing shown | live frame shown |
| Video entries (`youtu.be/…`) | cover image | cover image plus name and avatar |
| Channel name and avatar | no | yes |
| Live / not live detection | no | yes |
| Title filter | no | yes |
| Still frame on hover | video entries only | all tiles |

Twitch is fully functional without a key, including offline detection by image
comparison.

## Controls

- **Show / Refresh** — rebuild tiles from the text box / refetch images only
- **Columns** — how many tiles per row (narrow screens are capped at 2 or 1 automatically)
- **Auto refresh** — image refresh interval; costs no API quota
- **Hide offline** — hide tiles that are not live
- **Detect by image** — detect Twitch's "offline" placeholder by comparing images
- **Play all** — play every tile in an embedded player; this is the heavy mode
- **Title filter** — filter YouTube streams by title, e.g. `VCR STORY -clips`
  (space-separated terms match as OR; a leading `-` excludes)
- **API interval** — how often the YouTube API is queried; this drives quota use
- **Collection** — save up to five named channel lists
- **Resolved handles** — the `@handle → channel ID` pairs the API returned
- **Language** — UI language; **Auto** follows the browser
- Tiles: click to open the stream, drag to reorder (touch: long-press ~0.4 s),
  `x` to remove (**Remove**), `▶` to keep playing (`⏸` while playing)

### Still frame on hover

Hovering a YouTube tile loads the embedded player and stops it on the first
frame, leaving that moment as a still. This shows the current scene even for
streams whose cover image is stale. Up to 30 stills are kept, and each reverts to
the cover image 60 seconds after it appears. Videos whose owner disabled
embedding show the player's own notice instead.

## YouTube API key

1. Sign in to the Google Cloud console and create a project
2. Enable **YouTube Data API v3** in the API library
3. Credentials → Create credentials → API key
4. Paste it into the **YouTube API key** field; the button turns green on success
   and brick red on failure

The key is stored in localStorage in plain text, so clear the field before
handing the file to someone else.

Quota is 10,000 units/day on the free tier and resets at midnight Pacific Time.
One pass costs `channels + ceil(channels × 3 ÷ 50)` units — 69 channels is 74 per
pass, or 5,328/day at a 20-minute interval. The page shows the estimate for your
current settings. On overrun it stops calling the API until the next reset;
Twitch is unaffected.

Names and avatars for video entries cost 2 units per 50 videos and are not
fetched again afterwards (kept for 30 days).

If a handle cannot be resolved, paste the channel ID (`UC…`, 24 chars) instead —
that form needs no resolution and costs nothing.

## Hosting it on a site

Any host that serves static files will do. No PHP or Node.js runtime, no
database, no build step and no CORS proxy are needed — put `stream_tile.html`
somewhere and serve it. GitHub Pages, object storage and ordinary shared hosting
all qualify.

What the operator has to provide

- HTTPS. Exporting the API key in encrypted form uses Web Crypto, which requires
  a secure context; over plain HTTP that feature is unavailable
- For a public deployment, keep the links to the YouTube Terms of Service and the
  privacy policy (the two sections below)

What the operator does not have to provide

- An API key. Do not put one in the page. Each visitor enters their own key,
  which stays in their own browser and is billed to their own project. A key
  written into the page is readable in the source, and every visitor's usage
  would land on that single quota

What changes for visitors

- localStorage is per origin. A key or list entered locally does not carry over
  to the site; enter it again there, or import an exported file
- If the API key is restricted by HTTP referrer, register the site's origin. For
  local use from `file://`, use no restriction or an IP restriction
- `file://` has no origin, so the embedded player may not run there

## Settings export / import

**Export** saves the channel list, settings and resolved channel IDs as
JSON. The API key is excluded unless you tick the box, in which case a passphrase
is requested and the key is encrypted with AES-GCM-256 (PBKDF2-SHA256, 200,000
iterations). **Import** restores a file and asks for the passphrase if one is
embedded; the file is validated before anything is applied.

## Recent changes

- Hover loads the embedded player and stops it on the first frame as a still
- `▶` keeps a tile playing, `⏸` stops it; a "play all" checkbox was added
- Channel name and avatar for tiles entered as a video ID
- Resolved `@handle → channel ID` pairs listed on the page
- API key status (green / brick red) settled as soon as the key is entered
- Collections: up to five saved channel lists
- YouTube channels resolved through the Data API (handle → channel ID → live video)
- Bare 24-character channel IDs accepted; `tw:` / `ytc:` prefixes to force a platform
- Title filter for YouTube streams
- Offline detection by image comparison, including Twitch's placeholder image
- Quota guards: separate API interval, concurrency limit, failure cache, auto stop
- Layout for phones and tablets; long-press drag to reorder on touch
- Settings export / import with optional encrypted API key

## This page and YouTube API Services

This page uses YouTube API Services. By using it you agree to be bound by the
[YouTube Terms of Service](https://www.youtube.com/t/terms). See the
[Google Privacy Policy](https://policies.google.com/privacy) for how Google
handles data.

## Data handling

There is no server-side storage. The API key, channel list and settings are
stored only in your browser's localStorage and are never sent to the author or
any third party. Requests go to googleapis.com (YouTube Data API), ytimg.com,
jtvnw.net and yt3.ggpht.com (images) and www.youtube.com (embedded player) only.
No tracking, analytics or advertising. Clearing the browser's site data removes
everything. Each user supplies their own API key, and usage is counted against
that user's own Google Cloud project.

## License

MIT
