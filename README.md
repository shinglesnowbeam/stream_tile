# stream tile

*日本語版: [README.ja.md](README.ja.md)*

A single-file web page that shows Twitch and YouTube live streams as a grid of
still thumbnails. Open `stream_tile.html` in a browser — no server, no build, no
install. Nothing is played back, so bandwidth and CPU stay low. Your channel list
and settings are kept in the browser's localStorage.

## Quick start

Paste channels into the text box and press **表示** (Show). Separate entries with
spaces, newlines or commas.

| Source | Accepted input |
| --- | --- |
| Twitch | `twitch` · `https://www.twitch.tv/twitch` · `multitwitch.tv/aaa/bbb/ccc` |
| YouTube channel | `@YouTube` · `youtube.com/@YouTube` · `UCBR8-60-B28hp2BmDPdntcQ` |
| YouTube video | `youtu.be/<11-char id>` · `youtube.com/watch?v=<11-char id>` |
| Force a platform | `tw:<name>` · `ytc:UC…` |

Twitch needs no credentials. YouTube **channels** need a Data API key (below);
YouTube **videos** show their cover image without one.

## Controls

- **表示 / 更新** — rebuild tiles from the text box / refetch images only
- **列** — columns (narrow screens are capped at 2 or 1 automatically)
- **自動更新** — image refresh interval; costs no API quota
- **オフラインを隠す** — hide tiles that are not live
- **画像比較で判定** — detect Twitch's "offline" placeholder by comparing images
- **タイトル条件** — filter YouTube streams by title, e.g. `VCR STORY -clips`
  (space-separated terms match as OR; a leading `-` excludes)
- **API更新間隔** — how often the YouTube API is queried; this drives quota use
- Tiles: click to open the stream, drag to reorder (touch: long-press ~0.4 s),
  `x` to remove, hover for status and title

## YouTube API key

1. Sign in to the Google Cloud console and create a project
2. Enable **YouTube Data API v3** in the API library
3. Credentials → Create credentials → API key
4. Paste it into the **YouTube APIキー** field

An HTTP-referrer restriction blocks calls from `file://`; use no restriction or an
IP restriction when running locally. The key is stored in localStorage in plain
text, so clear the field before handing the file to someone else.

Quota is 10,000 units/day on the free tier and resets at midnight Pacific Time.
One pass costs `channels + ceil(channels × 3 ÷ 50)` units — 69 channels is 74 per
pass, or 5,328/day at a 20-minute interval. The page shows the estimate for your
current settings. On overrun it stops calling the API until the next reset;
Twitch is unaffected.

**未解決は検索で補う** is a last resort when a handle cannot be resolved: 100 units
per channel, off by default. Pasting the channel ID (`UC…`, 24 chars) is free.

## Settings export / import

**設定を書き出す** saves the channel list, settings and resolved channel IDs as
JSON. The API key is excluded unless you tick the box, in which case a passphrase
is requested and the key is encrypted with AES-GCM-256 (PBKDF2-SHA256, 200,000
iterations). **設定を読み込む** restores a file and asks for the passphrase if one
is embedded; the file is validated before anything is applied.

## Recent changes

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

There is no server. The API key, channel list and settings are stored only in
your browser's localStorage and are never sent to the author or any third party.
Requests go to googleapis.com (YouTube Data API), ytimg.com and jtvnw.net
(thumbnails) only. No tracking, analytics or advertising. Clearing the browser's
site data removes everything. Each user supplies their own API key, and usage is
counted against that user's own Google Cloud project.

## License

MIT
