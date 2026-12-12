# Jellyfin Screenshot + Frame-by-Frame Navigation

Add a **full-resolution screenshot button** and **frame-by-frame navigation** to the **Jellyfin web video player**, plus resolution and file-size badges on every card in the library. Useful if you scrub footage for reference frames, compare encodes, or just want a clean still from a film without a downscaled browser capture.

![Jellyfin web player with the screenshot and frame-step buttons](docs/player.png)

The repo holds two independent add-ons for the Jellyfin web client:

1. **Screenshot + frame stepping** (`grab-frame.js` + `server.py`): three extra buttons in the player controls.
2. **Quality + size badges** (`card-quality.js`): every poster card shows `4K · 22.8 GB` or `720p · 3.0 GB`. See [Quality + size badges on every card](#quality--size-badges-on-every-card).

Install either one, or both.

> Keywords: jellyfin screenshot, jellyfin frame by frame, jellyfin frame navigation, jellyfin capture frame, jellyfin full resolution screenshot, jellyfin web player snapshot, step frame.

## Screenshot + frame stepping

While watching anything in Jellyfin's web player you get three extra buttons in the on-screen controls:

![Close-up of the injected controls: previous frame, camera, next frame](docs/controls.png)

| Button | Action | Keyboard |
| --- | --- | --- |
| `navigate_before` (◀) | step back one frame | `,` |
| `photo_camera` (camera) | save a **full-resolution PNG** of the current frame | |
| `navigate_next` (▶) | step forward one frame | `.` |

Frame stepping uses the file's real frame rate (read from the item's media streams through the Jellyfin API, falling back to 25 fps), so one press is about one true frame.

The screenshot is a clean grab straight from the source file via ffmpeg, **not** a canvas capture of the `<video>` element, so you get the original resolution whatever your transcode or playback quality.

### How it works

Two small pieces:

1. **`grab-frame.js`** is injected into the Jellyfin web client. It draws the three buttons, handles frame stepping in the browser, and asks the helper service for a screenshot.
2. **`server.py`** is a tiny helper that runs on the **Jellyfin server machine**. When the camera button is pressed it resolves the playing item to its file path through the Jellyfin API and runs ffmpeg to extract a full-resolution PNG at that exact timestamp.

```mermaid
sequenceDiagram
    participant B as Browser (grab-frame.js)
    participant H as server.py on :9009
    participant J as Jellyfin API
    participant F as ffmpeg
    B->>H: GET /grab?id=ITEM&t=SECONDS&k=TOKEN
    H->>H: check token
    H->>J: look up the item's file path (API key)
    J-->>H: path and name
    H->>F: ffmpeg -ss SECONDS -i file -frames:v 1
    F-->>H: PNG written to OUTDIR
    H-->>B: PNG as a download
```

The browser calls `http://<jellyfin-host>:9009/grab` (same host name as the Jellyfin page), the service saves the PNG to `OUTDIR` and returns it, and the browser downloads it as `<title>_<h-mm-ss>.png`. A shared `GRAB_TOKEN` guards the service.

### Requirements

- A Jellyfin server you can run a small Python script next to.
- Python 3 (standard library only, no pip installs).
- `ffmpeg` (Jellyfin already ships one; you can point at it).
- Filesystem access from the helper to your media files, at the same paths Jellyfin reports (it reads them directly).

### Install

#### 1. Get a Jellyfin API key

Jellyfin dashboard: **Administration → API Keys → +**. Copy the key.

#### 2. Run the helper service

```sh
git clone https://github.com/teeaarbee/jellyfin-screenshot-frame-navigation.git
cd jellyfin-screenshot-frame-navigation

export JELLYFIN_API_KEY="paste-your-api-key"
export GRAB_TOKEN="pick-a-long-random-string"     # keep this secret
# optional overrides:
# export JELLYFIN_URL="http://127.0.0.1:8096"
# export FFMPEG="/Applications/Jellyfin.app/Contents/MacOS/ffmpeg"
# export OUTDIR="$HOME/jellyfin-screenshots"
# export PORT=9009

python3 server.py
```

Check it: `curl http://localhost:9009/health` should print `ok`.

To keep it running across reboots, see [`examples/`](examples): a macOS `launchd` plist (`com.example.jellyfin-frame-grab.plist`) and a Linux `systemd` unit (`jellyfin-frame-grab.service`). Each file has install steps in its header comment.

#### 3. Set the matching token in the browser script

Edit **`grab-frame.js`** and set `TOKEN` to the **same** value as `GRAB_TOKEN`:

```js
var TOKEN = "pick-a-long-random-string"; // must match GRAB_TOKEN on the server
```

If you run the service on a non-default port, also update `PORT` near the top.

#### 4. Inject the script into the Jellyfin web client

```sh
./reinject.sh
```

It looks for the Jellyfin web folder in the usual places (macOS app, Debian package, the Linux bin folder and the official Docker image) and adds a `<script>` tag for `grab-frame.<VERSION>.js` to its `index.html`. It is idempotent, so running it twice is fine. If detection misses, point it at the right place:

```sh
JELLYFIN_WEB=/usr/share/jellyfin/web ./reinject.sh
```

Then **hard-refresh** the Jellyfin page (`Cmd/Ctrl+Shift+R`) and start playing something. The buttons appear in the player control bar.

**Jellyfin updates overwrite the web folder.** Re-run `./reinject.sh` after each update. Bump `VERSION` in the script to bust the browser cache when you change the JS.

### Configuration reference (`server.py`)

| Env var | Required | Default | Purpose |
| --- | --- | --- | --- |
| `JELLYFIN_API_KEY` | Yes | | Jellyfin API key used to resolve the playing file |
| `GRAB_TOKEN` | Yes | | Shared secret; must match `TOKEN` in `grab-frame.js` |
| `JELLYFIN_URL` | No | `http://127.0.0.1:8096` | Jellyfin base URL |
| `FFMPEG` | No | `ffmpeg` | ffmpeg binary path |
| `OUTDIR` | No | `~/jellyfin-screenshots` | Where PNGs are written |
| `PORT` | No | `9009` | Listen port |
| `BIND` | No | `0.0.0.0` | Listen address |

Endpoints: `GET /health` returns `ok`; `GET /grab?id=<itemId>&t=<seconds>&k=<token>` returns the PNG. Wrong token gives 403, unknown item or missing file gives 404 or 502.

### Security notes

- The helper binds `0.0.0.0` by default so a browser on **another device** can reach it. Because it is network-reachable, **set a strong `GRAB_TOKEN`**; it is the only thing gating screenshot requests. Consider firewalling the port to your LAN.
- The token travels in the request URL over plain HTTP, and it sits in `grab-frame.js`, which anyone who can load your Jellyfin web client can read. Treat it as a LAN convenience lock, not real authentication.
- The helper reads your media files directly and writes PNGs to `OUTDIR`. It only serves frames for the item id you pass it.
- No secrets are stored in this repo. Your API key and token come from environment variables and the one line you edit in `grab-frame.js`.

## Quality + size badges on every card

`card-quality.js` is a second, **standalone** add-on: no helper service, no API key, no configuration. It stamps every poster card and list row in the web client with the file's resolution and size:

![Two copies of the same film, each card showing a resolution and size badge](docs/card-quality.png)

Hover a badge for the full detail (file path, exact dimensions, video codec and bitrate):

```
/media/movies/Some Film (2011)/Some Film (2011).mp4
1888x1062  ·  HEVC  ·  15 Mbps
```

That is usually the fastest way to answer "I have this title twice: which one is the good copy, and where does it actually live?".

### Install

```sh
./reinject-card-quality.sh
```

Same auto-detection and the same override as `reinject.sh` (`JELLYFIN_WEB=/usr/share/jellyfin/web ./reinject-card-quality.sh`), and the same caveat: **Jellyfin updates wipe the web folder**, so re-run it afterwards. Then hard-refresh the page.

### Notes

- Sizes are decimal GB, so they match what your file manager reports.
- Item data comes from the Jellyfin API in batches of 50, using the browser's own logged-in session (`window.ApiClient`). Nothing is stored and no key is embedded in the script.
- Cards with no single file behind them (series, seasons, collections, people) are skipped.
- Turn it off in one browser without uninstalling: `localStorage.jfCardQuality = "off"`, then refresh.
- Browsers cache `index.html`, so after bumping `VERSION` do a hard refresh (or load `/web/index.html?cb=2` once), or you will keep running the old script.

## Project structure

```
grab-frame.js              player buttons, frame stepping, screenshot request (injected)
server.py                  stdlib HTTP helper: /health and /grab, resolves the file, runs ffmpeg
reinject.sh                copies grab-frame.js into jellyfin-web and adds the <script> tag
card-quality.js            resolution and size badges on cards (injected, standalone)
reinject-card-quality.sh   same, for card-quality.js
examples/                  launchd plist (macOS) and systemd unit (Linux) for server.py
docs/                      screenshots used in this README
```

## Platform notes and limitations

- Developed on macOS (Jellyfin.app). The web client injection and the helper are plain HTML/JS and stdlib Python, so it works anywhere Jellyfin runs; you just need the right `jellyfin-web` path (`reinject.sh` covers the common ones) and an ffmpeg path.
- The helper speaks plain HTTP and the button calls it with the same scheme as the Jellyfin page. If you open Jellyfin over HTTPS, the helper needs TLS in front of it on port 9009 (for example a reverse proxy) or the browser will refuse the request.
- Injection edits files inside the Jellyfin install, which Jellyfin does not officially support. Updates undo it; re-run the scripts.

## Status

Works and in use; last changed August 2026 (card badges added).

## License

MIT, see [LICENSE](LICENSE).
