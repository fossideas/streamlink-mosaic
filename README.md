# Streamlink Mosaic Web Frontend

A frontend web page that shows several live video streams by streamlink, side by side in a mosaic. It plays the MPEG-TS streams served by `streamlink --player-external-http`, using [mpegts.js](https://github.com/xqq/mpegts.js) (included, so the page needs no internet connection of its own). This code uses 3 Youtube Live Streams through streamlink as example, but you are free to add more and other sources compatible with StreamLink.

## Contents

| File | Purpose |
|---|---|
| `index.html` | The mosaic page. Stream list and settings are at the top of this file. |
| `mpegts.js` | The player library (v1.8.2, built from the supplied source). |
| `streamlink-cors.patch` | Patch for streamlink so a web page is allowed to read its HTTP output. |

## Requirements

- [streamlink](https://streamlink.github.io/) installed and working.
- A modern browser with Media Source Extensions (Chrome, Edge, Firefox). Streams must be H.264/AAC, which is what YouTube provides.

## 1. Patch streamlink (once)

Stock streamlink's HTTP server sends no CORS header, so browsers refuse to let a web page read it. The patch makes it send `Access-Control-Allow-Origin: *` and answer CORS `OPTIONS` requests. Nothing else changes: the same URLs, ports and behaviour as before.

**With `patch`** (Linux/macOS), from the folder that contains `streamlink_cli`, usually `site-packages`:

```
cd "$(python3 -c 'import streamlink_cli,os;print(os.path.dirname(os.path.dirname(streamlink_cli.__file__)))')"
patch -p1 < /path/to/streamlink-cors.patch
```

Upgrading streamlink replaces the patched file, so re-apply it after an upgrade. The patch was made against streamlink 8.6.3; the script also works on older releases as long as `output/http.py` still has the same two lines it looks for.

## 2. Start the streams

One streamlink process per stream, each on its own port:

```
streamlink --player-external-http --player-external-http-port 8081 https://youtu.be/gCNeDWCI0vo 360p
streamlink --player-external-http --player-external-http-port 8082 https://youtu.be/b4tE5aKhtlg 360p
streamlink --player-external-http --player-external-http-port 8083 https://youtu.be/oPy8a-TCjzA 360p
```

## 3. Open the page

Open `index.html` in your browser (double-click it or drag it into a window). It connects to `http://127.0.0.1:8081`, `:8082` and `:8083`.

## Adding or changing streams

Edit the `STREAMS` list at the top of `index.html`:

```js
const STREAMS = [
  { name: "Stream 1", url: "http://127.0.0.1:8081" },
  { name: "Stream 2", url: "http://127.0.0.1:8082" },
  { name: "Stream 3", url: "http://127.0.0.1:8083" },
  { name: "Stream 4", url: "http://127.0.0.1:8084" },   // new one
];
```

Add a line, start a matching `streamlink` on that port, and reload the page. The grid adapts automatically.

Other settings in the same block:

| Setting | Default | Meaning |
|---|---|---|
| `MIN_TILE_WIDTH` | `420` | Minimum tile width in pixels. Smaller values give more columns. |
| `BUFFER_SECONDS` | `4` | Video cushion built before playing, and again after any underrun. Higher = smoother but further behind live. Raise it (6-10) if a stream still stutters. |
| `MAX_LATENCY_SECONDS` | `20` | If playback ever falls this far behind live, it skips ahead. |
| `STALL_SECONDS` | `8` | A tile whose video clock does not move for this long reconnects. |

## Using the page

Each tile has a header with a status dot (green = live, orange = connecting/buffering, red = error), the stream's resolution, download speed and current buffer (`buf 4.2s`), and four buttons:

- **Speaker**: sound on/off. Tiles start muted (browsers require this for autoplay). Turning one on mutes the others.
- **⟳**: reconnect this stream.
- **⤢**: make the tile span the full row.
- **⛶**: fullscreen (double-clicking the video does the same).

The top bar has **Mute all** and **Reload all**.

Playback deliberately stays a few seconds behind live: streamlink delivers streams in segment-sized bursts, so the page keeps a cushion (`BUFFER_SECONDS`) to avoid constant "Buffering" pauses, like VLC's network cache does.

If a stream drops, ends or stalls for `STALL_SECONDS`, the tile reconnects automatically (waiting 3 s, then longer, up to 15 s between attempts).

## Troubleshooting

- **"Stream unavailable"**: streamlink is not running on that port, or it has not been patched (the browser console, F12, shows a CORS error in that case). Run `python3 patch_streamlink.py` and restart streamlink.
- **Keeps buffering**: raise `BUFFER_SECONDS`. If the tile reads "Stalled: data arriving but video stuck", the stream's timestamps jumped (browsers handle this worse than VLC); it reconnects by itself.
- **Only one browser tab works**: streamlink serves one client at a time per port. Close other tabs or players using the same ports.
- **No picture, "Playback error"**: the browser lacks support for the stream's codec. Try Chrome or Edge.
- **No sound**: tiles start muted; click the speaker button.
- **Stream ended**: when the YouTube broadcast finishes, the tile keeps retrying until streamlink serves a new one.

## License

`index.html`, `streamlink-cors` are free to use and modify, under UNLICENSE license. mpegts.js is © its authors and licensed under Apache-2.0.  

## Contact
Send feedback and suggestions to fossideasdev@gmail.com
