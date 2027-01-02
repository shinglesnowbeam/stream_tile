# stream tile

*日本語版: [README.ja.md](README.ja.md)*

A single HTML file that shows Twitch and YouTube live streams as a grid of still
thumbnails. Open `stream_tile.html` in a browser: no server, no build, no
install. By default nothing is played back, so bandwidth and CPU use stay low.
Your channels and settings are kept in your browser.

## Where the author publishes it

There are only two places:

- GitHub (the file): <https://github.com/shinglesnowbeam/stream_tile>
- Cloudflare (a site ready to use): <https://stream-tile.cokeraita.workers.dev/>

shinglesnowbeam and cokeraita are the same person, as stated in the X profile
(<https://x.com/shinglesnowbeam>).

A copy anywhere else was put there by someone else. It may have been modified to
send what you enter elsewhere. Do not enter an API key on a site if you do not
know who runs it.

## Quick start

1. Add channels: in **All**, press **+ Add** and paste channels, separated by
   spaces
2. Put them in a list: select tiles with the circles and choose **Add to list…**,
   or drag tiles onto a list in the sidebar
3. Watch: press a list in the sidebar to see its thumbnails. Press an image to
   open the stream, or a name to edit the entry
4. Back up: in **All**, use **Export** in the ⋮ menu

| Source | Accepted input |
| --- | --- |
| Twitch | `twitch` · `https://www.twitch.tv/twitch` · `multitwitch.tv/aaa/bbb/ccc` |
| YouTube channel | `@YouTube` · `youtube.com/@YouTube` · `UCBR8-60-B28hp2BmDPdntcQ` |
| YouTube video | `youtu.be/<11-char id>` · `youtube.com/watch?v=<11-char id>` |
| Force a platform | `tw:<name>` · `ytc:UC…` |
| Several channels of one streamer | `tw:aaa+@bbb` (joined with `+`), or as below |

You can also paste plain text with names and URLs. Each name becomes one entry.

```
Taro Yamada
https://www.youtube.com/@yamada_sample
https://www.twitch.tv/yamada_sample

Hanako: https://www.twitch.tv/hanako_sample
```

More detail is on the **Help** page in the sidebar.

## Screens

**All** is where you manage entries. A list is where you watch streams.

### All

- One entry holds a streamer's Twitch and YouTube channels, reading, tags, memo,
  icon, background image and background color. The image is shown behind the entry's page;
  the color is used on its cards in All and Live too. To pick the color,
  press the icon or image to open the eyedropper (the arrow keys move it, Enter picks; − and + change the size of the image),
  or press **Choose a color** for the color picker. In browsers without an eyedropper, move the mark on the image and press **Use this color**. Images are reduced to 960px and
  about 50 KB
- While the first channel (★) of an entry is live, its other channels are hidden
- Filter (by tag, list or text), sort, and switch between tile view and list view
  (on narrow screens such as phones, sorting and the view switch are in the ⋮ menu)
- Sorted by name, scrolling fast shows the first letter in large type (from the reading)
- A list opened in All (**⋮** on the list > **Organize this list**) shows the tags of that list in the band and on the
  cards, where you can filter by them and edit them. Profile tags are shown when no list is open
- Archive: put away lists you no longer use. Their entries and tags are kept, but they
  no longer appear in list pickers and filters
- **Favorites**: click the star on an entry and it comes first in **All**, **Live now** and **Bench**. Your own
  manual order and the order inside a list do not change
- **Bench**: puts entries you do not watch now out of **All** and **Live now**. Select them in **All** and press
  **To bench**, or drop them onto **Bench** in the sidebar. They stay there, with no time limit, until you bring
  them back. Lists keep them. **Stream tiles**, under **Bench** (press the
  triangle next to it), shows the streams of everyone on the bench
- Trash: deleted entries and lists can be restored. Tags used only by entries in the trash
  stay out of the tag band of **All** until you restore them
- **Merge duplicate channels** appears in the ⋮ menu of **All** when the same YouTube channel is registered both by
  @handle and by channel ID. Tags, memos and lists move to the entry that stays
- **Sync my devices**, in the ⋮ menu of **All**, keeps entries, lists, tags and more the same on your own
  devices (see "Sync my devices" below)
- **Erase all data**, in the ⋮ menu of **All**, removes entries, lists, tags, trash, settings,
  the API key and images from this browser, as if opened for the first time. It cannot be
  undone, so export first
- **Appearance**: theme (light or dark), color (from a chart or an
  eyedropper), background image, tile transparency (entry colors turn transparent too;
  without a background image, cards fade into the color of the page. On cards, entry colors are mixed with
  65% white in the light theme and 60% black in the dark theme) and tiles per row (auto or 1 to 10;
  narrow screens keep their own number).
  **Use the same look in lists** applies it to every list
- Press TW or YT on a tile, or the icon next to a channel on an entry's page, to open
  that channel
- **Live** in the sidebar shows only the entries streaming now, with their screens.
  YouTube stream titles show under the name and can be searched (Twitch titles are not
  available)
- Select entries in **All** or **Live** to open the live ones (up to 12) in Watch mode from the
  top row
- On phones, pulling down from the top reloads any screen (not while entries are selected,
  and not in Watch mode)
- The letters TW and YT glow while that channel is live. For YouTube, only while a
  check made in a list or with the **Live now?** button is still recent. Turn it off with **Glow when live** under
  **Appearance**

### Lists

- Switch lists from the sidebar or from the list name at the top. Use ⋮ next
  to a list in the sidebar (or right-click it) to change its color or name, organize it,
  archive it or move it to the trash
- The order, the channels in the list and the title filter are saved as soon as
  you change them
- **Replace video URLs with channels**, in the ⋮ menu of a list or of **All**: an entry registered by video URL does
  not show that person's next stream. This turns the ones you select into channel entries. Leave out streams that
  always run under the same video, such as live cameras
- Tags: add them with **⋮** on a tile, or under **Lists and tags in them** on an entry's page in
  All (the TW and YT channels of one entry share the same tags); rename, color, delete or add tags with **Edit** at the
  right end of the band. While editing, click a tag to pick one of 11 colors (the band in All works the same way, and so does **Edit profile tags** on an entry's page. There, **Edit this list’s tags** at the end of a list's **+ Tag** menu opens the band of that list). Tags on a tile follow the order of the band until you drag them (press and hold first on a touch screen); then they stay where you put them. Grouping by tag goes by the one at the far left, then by the next ones. Press the handle below the
  band, or drag it up or down, to fold and open the band. Click a tag to filter, Ctrl-click to add one, Shift-click to select a range, drag to reorder.
  Lists with both platforms also get TW and YT chips
- Order: tiles show in groups, in the order of the tag band, and move to their group when
  you tag them. A tile with several tags goes with the one that comes first in the band.
  Drag to reorder tiles that have the same tags
- Search by name, ID or tag. People found by name or ID are shown even while offline; people found only
  by a tag follow **Hide offline**
- Label shapes: profile tags are square, lists look like ruled paper, tags in a list
  look like torn tape
- The counts, API usage and update time are at the top right. In a narrow window they
  show at the bottom of the open tag band instead (below the tiles when a list has no
  tags). Hovering ↻ shows them too
- **Remove from list** is near the top of the **⋮** menu on a tile
- **Hide for now**, in the same menu, hides a tile in that list for 12 hours; click its name
  below the tiles to bring it back. Twitch tiles also show it in the middle; YouTube tiles
  do not, because nothing may cover the YouTube player
- Tiles: drag to reorder (touch: long-press for about 0.4 s), `▶` to play in place
- **Watch mode**: press the film projector button at the top, click up to 12 tiles to watch,
  then **Watch these N**. They fill the screen and play muted. On YouTube
  tiles, the speaker in the bottom row turns the sound on, one tile at a time. **Close tiles**
  drops tiles while watching. Your choice stays when you return to the list; **Exit** clears it.
  Twitch needs at least 400×300 pixels per tile and an https site. When the tiles you picked
  do not get that at one size, a window opens first: choose TW or YT for those live on both,
  and leave out what does not fit. Twitch is then shown large and YouTube small. Entries not
  yet checked for a YouTube stream are checked with the API at that moment. Twitch may show its
  own ads. In a local file, everything stays still
- The row below a tile: the color at the left end is the platform (purple for Twitch,
  red for YouTube); the icon and name are on the right; long names slide
  now and then to show the rest

**Display settings** in the sidebar

| Item | What it does |
| --- | --- |
| Group by tag | Shows tiles in groups, in the order of the tag band (on by default). Untick it to return to your own order |
| Sort by tag | Only while **Group by tag** is off. Rearranges the tiles once in tag order. Can be undone right afterwards |
| Hide offline | Hides tiles that are not live. While the YouTube API is paused, channels that could not be checked are counted as unknown, and video URLs known to have ended stay hidden |
| Refresh YT as stills | Shows a still of the current scene on live YouTube tiles on screen, every 5 minutes (at the Auto refresh interval if that is longer; no repeats if it is off) |
| Play all | Plays the streams on screen in embedded players, muted: Twitch with up to 3 columns (each tile needs at least 400×300 pixels; pictures that are only too low are made 300 high), YouTube with up to 6; with more columns they stay stills. A pause mark stays on a YouTube thumbnail until the video appears; tiles scrolled out of view are stopped. **No column limit (no guarantee)**, shown below it, removes the column limits (Twitch still needs its minimum size). This is the heavy mode |
| Columns | Tiles per row, shared with **Live**. Phones and other narrow screens keep their own number, 2 or 1 until you choose. When tiles get narrow, their tags are hidden to leave room for the name (press **⋮** to see them) |
| Auto refresh | How often images are refetched. Uses no API quota |
| Title filter | Filters YouTube streams by title, e.g. `VCR STORY -clip` (any term may match; a leading `-` excludes) |
| Theme, color, background image | Light or dark, a page color for all lists, and an image for all lists or the open list only |
| Detect by image | Recognises Twitch's "offline" picture |
| YouTube API key | Enter your key here. The button turns green when it works |
| API interval | How often YouTube is queried. This drives quota use |
| Notify about new versions | Checks GitHub once a day and shows a notice when there is a new version. **Update** downloads it and reopens the page |

### Stills for YouTube

Live YouTube tiles on screen are loaded in the embedded player one at a time and stopped
on the current scene, so you can see what is going on even when the cover image is stale,
as with Twitch. They are refreshed every 5 minutes while on screen, and kept for 10 minutes
after they scroll out of view. Hovering a tile loads it right away (or refreshes a still
older than a minute). Pressing the middle of a still plays it in place;
stopping it with ⏸ leaves a still of that scene.

To keep the load down, there is a 2-second pause between tiles, and a refresh moves the
player that is already loaded to the current scene. If it does not advance, it is loaded again.

Untick **Refresh YT as stills** in Display settings to load stills on hover only. An API key
is needed to know which channels are live. This does not work when the page is opened as a
local file.

## YouTube API key

Twitch works fully without a key. The key only matters for YouTube.

| Feature | No key | With key |
| --- | --- | --- |
| Channels (`@handle` / `UC…`) | not shown | finds and shows the live video |
| Videos (`youtu.be/…`) | cover image only | name and icon too |
| Live / not live detection | no | yes |
| Title filter | no | yes |

Getting a key

1. Sign in to the [Google Cloud console](https://console.cloud.google.com/) and
   create a project
2. Under APIs & Services, open Library and enable **YouTube Data API v3**
3. Under Credentials, choose Create credentials, then API key
4. Under API restrictions, select only YouTube Data API v3. Do not choose
   Websites under Application restrictions: this page sends no referrer, so the
   key would be refused
5. Paste it into **YouTube API key** in **Display settings**

The key is stored in the browser's localStorage without encryption.

The free quota is 10,000 units a day and resets at midnight Pacific Time. One
pass costs `channels + ceil(channels × 3 ÷ 50) + ceil(videos ÷ 50)` units. For
69 channels and no videos that is 69 + 5 = 74, or 74 × 72 = 5,328 a day at a
20-minute interval. **Display settings** shows the estimate for your setup. When
the quota runs out, the page stops calling the API until the next reset. Twitch
is not affected.
Results are kept in the browser for the API interval (up to 20 minutes when it is
set to manual) and reused when you reopen the page or switch lists. Press ↻ to
check everything again. All devices using the same key share one quota, so choose
a longer interval when you use several.
If the key itself or its settings are refused, a separate message says what to fix.

## Export and import

Both are in the ⋮ menu of **All**.

- Export everything to one file, or only the lists you select
- You choose where to save each time. Browsers without a save dialog use the
  download folder
- Tags, memos and the API key are included only if you tick them, and are then
  encrypted with a passphrase (AES-GCM-256, PBKDF2-SHA256, 600,000 iterations).
  Entry names, lists, icons, and entry background images and colors are not encrypted
- The passphrase is not kept anywhere. If you lose it, the encrypted parts cannot
  be opened
- Entry background images are included when you export everything, unless you untick them;
  each is up to about 68 KB in the file
- The trash and the background images of the screens and lists are not exported. Exports of
  selected lists leave out icons and entry background images too
- Files up to 100 MB can be imported
- You can cancel an import from the passphrase dialog too; nothing is changed
- When an import overlaps with what you have, choose to merge, skip, replace or keep
  both. You are asked about each channel whose URL differs. Display settings and your
  API key stay as they are, and **Undo** is offered right after
- If a file is damaged, or does not fit in the browser's storage, the import is
  cancelled and your data stays as it was

## Sync my devices

Use **Sync my devices** in the ⋮ menu of **All**. One encrypted file goes into a shared folder such as
Google Drive, OneDrive or iCloud Drive, and each device reads and writes it. No server is involved.
This sync is for you alone.

1. On the first device press **Create new**, choose where to save, and set a passphrase
2. On the others press **Choose existing**, pick the same file and enter the same passphrase. If the
   device already has entries, choose whether to merge or replace them

- The switch next to **Sync my devices** in ⋮ turns sync on or off for this device only. While it is off,
  the file is neither read nor written. The setup is kept, and turning it on merges the changes from both sides
- The sync window lists the devices in the sync and when each last wrote the file. You can rename this device
- **Remove all devices** resets the sync on every device and sets a new passphrase. Entries and lists stay on
  each device. To sync again, enter the new passphrase there
- Synced: entries, lists, tags, memos, trash, the API key, entry backgrounds
- Separate on each device: columns, theme, background images of screens and lists
  (never overwritten by the sync), tiles not in any list
- In Chrome and Edge on Windows, Mac, Android and ChromeOS, the file is read when the page opens and
  written when something changes. While the page stays open, it is read again about every 2 minutes for the first
  10 minutes, then every 5 minutes. If permission is needed, press **Read the file** at the bottom
- iPhone, iPad, Safari and Firefox cannot remember where a file is. Choose it each time with
  **Read the file**, and after changes replace the file of the same name with **Write the file**.
  Chrome and Edge on iOS work this way, too
- This has not been tested on a real iPhone, iPad or Mac
- Changes made in different places on two devices are merged. Only when the same place was changed are
  you asked which to keep. Memos keep both
- Everything in the file is encrypted (AES-GCM-256, PBKDF2-SHA256 with 600,000 rounds). The passphrase
  is not stored unless you let the browser save it as a password; each browser keeps only the derived key, in a form that cannot be extracted. If you
  forget the passphrase, new devices cannot open the file
- How soon a change arrives depends on your cloud storage

## Hosting it on a site

Any host that serves static files will do. Put `stream_tile.html` there; nothing
else is needed. Cloudflare, Firebase Hosting, GitHub Pages and ordinary shared
hosting all qualify. `index.html` only forwards to `stream_tile.html`, and
`wrangler.jsonc` is the Cloudflare configuration. Both are optional.

- If you edit the script, update its hash in the CSP `script-src` too, or the page
  will not run. The browser console shows the correct value
- Serve it over HTTPS. Encryption uses Web Crypto, so over plain HTTP the API
  key, tags and memos cannot be exported
- Do not put an API key in the page. Each visitor enters their own key, which
  stays in their own browser. A key written into the page can be read in the
  source, and every visitor's usage would land on one quota
- For a public site, keep the links to the YouTube Terms of Service and the
  privacy policy (the two sections below)
- Data is stored separately for each site. To bring over data from a local file,
  export it there and import it on the site
- To update, press **Update** on the notice. Channels and settings stay.
  This affects only the browser you pressed it in; the file itself is unchanged, and you can go back from the top of **Help**
- What changed is listed in **About this version**, in the ⋮ menu of **All**. You can check for updates there too
- To update every browser, replace `stream_tile.html`

Opened as a local file (`file://`), the page cannot play YouTube inside a tile.

## This page and YouTube API Services

This page uses YouTube API Services. By using it you agree to be bound by the
[YouTube Terms of Service](https://www.youtube.com/t/terms). See the
[Google Privacy Policy](https://policies.google.com/privacy) for how Google
handles data.

## Data handling

There is no server-side storage. Channels, settings and the API key are stored in
your browser's localStorage, and background images of lists and entries in IndexedDB. They
are never sent to the author or any third party. If you use **Sync my devices**, an encrypted file is
saved where you choose. The page connects only to:

| Host | Purpose |
| --- | --- |
| `www.googleapis.com` | YouTube Data API |
| `i.ytimg.com` · `yt3.ggpht.com` · `yt3.googleusercontent.com` | YouTube thumbnails and icons |
| `static-cdn.jtvnw.net` | Twitch thumbnails |
| `www.youtube.com` | Embedded player |
| `player.twitch.tv` | Embedded Twitch player, only while playing in Watch mode or with Play all |
| `raw.githubusercontent.com` | Checking for and downloading new versions. Checking can be turned off in **Display settings** |
| The site it is hosted on | Checking for new versions. Turned off by the same setting |

This tool itself does no tracking, analytics or advertising; the embedded players may show
YouTube and Twitch ads. Clearing the browser's site data
removes everything. Each user supplies their own API key, and usage is counted
against that user's own Google Cloud project.

## License

[MIT](LICENSE)

The Bench icon is not covered by the MIT license: [bench](https://thenounproject.com/icon/bench-2071367/) by
fahmistudio (The Noun Project), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Resized, lines made
thicker.

The Twitch and YouTube names and icons are trademarks of their owners and are not
covered by the MIT license. They are used only to show where a channel streams. This
tool is not affiliated with or endorsed by Twitch or YouTube.
