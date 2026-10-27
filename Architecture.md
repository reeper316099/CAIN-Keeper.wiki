# Architecture

CAIN Keeper is a small local web app. A Python server renders pages and exposes a JSON API, plain JavaScript in the browser edits whole documents, and everything lands in JSON files on disk. There is no database, no frontend framework and no build step.

```
 desktop window (pywebview)  or  browser tab
                 |
                 |  HTTP on 127.0.0.1:8000
                 v
 main.py  (FastAPI: Jinja2 pages + JSON API)
    |-- dice.py     pure dice engine
    |-- models.py   default shape of every document
    |-- updater.py  GitHub release check, git pull
    '-- storage.py  the ONLY module that touches disk
                 |
                 v
 data/  (plain JSON files)
```

## Files

| File / folder | Purpose |
| --- | --- |
| `main.py` | The FastAPI app: HTML pages and the JSON API. Also the entry point and the native-window launcher. |
| `storage.py` | The only module that touches the filesystem. Atomic JSON writes, one lock per file, data-folder selection. |
| `models.py` | Default shape of every document, plus sheet constants (skills, GM moves, Blast, default kit). |
| `dice.py` | Dice engine. Pure functions, no I/O. |
| `updater.py` | Checks GitHub for a newer release; `git pull` for source installs. |
| `VERSION` | This build's version. Overwritten at build time for packaged builds. Source runs use `git describe` instead. |
| `templates/` | Jinja2 pages. `base.html` holds the sidebar and the dice panel. |
| `static/js/app.js` | Shared helpers: API wrapper, two-way binding, pip trackers, autosave, textarea auto-sizing, modals, update dialog. |
| `static/js/dice.js` | The dice panel. |
| `static/js/exorcist.js`, `sin.js`, `mission.js`, `library.js` | One script per page. |
| `static/css/style.css` | The dark theme, with a single accent colour. |
| `data/` | Saves (see [Data and Backups](Data-and-Backups)). |
| `assets/icons/` | The app icon as `.ico`, `.icns` and `.png`. |
| `installer/` | Inno Setup script and AppImage files. |
| `cain_keeper.spec` | PyInstaller recipe. |
| `scripts/` | `smoke_test.py` and `generate_icons.py`. |
| `.github/workflows/` | Package workflows. |
| `.gitea/workflows/` | A macOS workflow for a self-hosted Gitea runner. |

## How saving works

Pages are rendered by the server, but the sheets themselves are driven by the browser. The page **GETs a whole document** (an exorcist, a sin, the tracker), edits it in memory through `data-bind` attributes, and **PUTs the full object back**, debounced to 500 ms after the last edit. Because every write replaces a whole document, there is no partial-update logic to maintain.

`storage.py` makes each write safe: it writes to a temp file in the same folder, flushes and fsyncs, then `os.replace`s it over the real file. There is one `threading.Lock` per file path, which is all the concurrency control a single-user app needs.

`models.py` has a factory for each document (`new_exorcist()`, `new_sin()`, ...) and `merge_defaults()`, which back-fills any fields an older file is missing. Adding a field later therefore never breaks existing saves.

## The JSON API

Documented live at `/api/docs`. In outline:

| Route | Purpose |
| --- | --- |
| `GET/POST /api/campaigns` | list and create campaigns |
| `GET/PUT/DELETE /api/campaigns/{cid}` | one campaign |
| `GET/POST /api/campaigns/{cid}/exorcists` | list and create exorcists |
| `GET/PUT/DELETE /api/campaigns/{cid}/exorcists/{eid}` | one exorcist |
| `POST/DELETE /api/campaigns/{cid}/exorcists/{eid}/photo` | ID-card photo |
| `GET/POST /api/campaigns/{cid}/sins`, `GET/PUT/DELETE .../sins/{sid}` | sins |
| `GET/PUT /api/campaigns/{cid}/mission` | live session tracker |
| `POST /api/campaigns/{cid}/mission/archive` | End Session: archive a summary |
| `GET/PUT /api/campaigns/{cid}/mission/history` | archived sessions |
| `GET/DELETE /api/campaigns/{cid}/rolls` | roll history |
| `POST /api/campaigns/{cid}/roll` | roll and log it to the campaign |
| `POST /api/roll` | roll without logging |
| `GET/PUT /api/library` | the Blasphemy Library |
| `GET /api/reference` | static rules data for the UI |
| `GET /api/update`, `POST /api/update/refresh`, `POST /api/update/git-pull` | update check |

Pages live at `/`, `/campaigns/{cid}/exorcists`, `.../sins`, `.../mission`, `.../rolls`, `.../settings`, `/library` and `/cat`. Uploaded photos are served from `/uploads/{cid}/{filename}`.

## Dice

`dice.py` is pure functions with no I/O. Each returns a plain dict carrying a `kind`, a `label` and a one-line `summary`, and that same dict is rendered by the panel and written unchanged to `roll_history.json`. It uses `random.SystemRandom`. The entry point is `roll(kind, params)`.

## Running as a packaged app

`storage.py` detects a PyInstaller build (`sys.frozen`) and sets:

* `BASE_DIR`: next to the executable (frozen) or next to the source.
* `IS_INSTALLED_APP`: true for a macOS `.app` bundle (the executable path contains `/Contents/MacOS/`), a Linux AppImage (the `APPIMAGE` variable is set), or a Windows Program Files install.
* `DATA_DIR`: `CAIN_KEEPER_DATA` if set, otherwise a per-user app-data folder when `IS_INSTALLED_APP`, otherwise `BASE_DIR/data`.

`updater.py` reuses `IS_INSTALLED_APP` to decide whether to point you at the installer or the portable zip.

Static files are served with `Cache-Control: no-cache`, so a browser or web view revalidates them on every load. That stops a stale script or stylesheet surviving an in-place update.

## The native window

When `--native` is on (the default for packaged builds), `main.py` starts the server on a background thread and shows it with [pywebview](https://pywebview.flowrl.com/): WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux. A few details:

* `pywebview` is imported lazily, only when a window is wanted.
* If nothing is listening on the port, it starts the server itself. If something already is (a second launch, a dev server), it just opens a window on that.
* If the window can't be created, it falls back to the browser. On Linux it first checks for `DISPLAY` or `WAYLAND_DISPLAY`, because GTK exits the whole process with no catchable error when there is no display.
* When the window closes, the server is told to shut down.

## Update check

`updater.py` makes one `GET` to the GitHub Releases API using only the standard library, fails silently on any error, and only compares clean `vMAJOR.MINOR.PATCH` tags. A packaged build reads its version from the bundled `VERSION` file, a source checkout from `git describe --tags --always --dirty`. See [Updating](Updating).
