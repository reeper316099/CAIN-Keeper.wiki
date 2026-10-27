# Running from Source

You can run CAIN Keeper straight from the repository with Python. This is the way to go if you want to hack on it, or if there is no packaged build for your platform.

**Requirements:** Python 3.10 or newer.

```
git clone https://github.com/reeper316099/CAIN-Keeper.git
cd CAIN-Keeper
```

## The setup scripts

| Platform | Command |
| --- | --- |
| Windows | double-click `setup.bat` |
| macOS / Linux | `./setup.sh` |

Both create a virtual environment in `.venv`, install `requirements.txt`, start the server and open `http://127.0.0.1:8000` in your default browser. Run the same script again next time. It only reinstalls what changed.

### Linux: install the system packages first

`requirements.txt` asks Linux for `pywebview[gtk]`, which builds PyGObject from source. That needs system development packages, and without them the install step (and so `./setup.sh`) fails. On Debian/Ubuntu:

```
sudo apt install libgirepository-2.0-dev libgirepository1.0-dev pkg-config python3-dev \
  libcairo2-dev libgtk-3-dev libwebkit2gtk-4.1-dev gir1.2-gtk-3.0 gir1.2-webkit2-4.1
```

**If you only want the browser version**, you don't need any of that. The native window library is only imported when you ask for the desktop window, so you can install the rest by hand and skip it:

```
python3 -m venv .venv && source .venv/bin/activate
pip install fastapi "uvicorn[standard]" jinja2 python-multipart
python main.py --open
```

## Starting by hand

Once the environment exists:

```
python main.py            # serve only
python main.py --open     # serve and open your browser
python main.py --native   # serve and open a native app window (needs pywebview)
python main.py --port 9000
```

## Command-line options

| Option | Meaning |
| --- | --- |
| `--host HOST` | Address to listen on. Default `127.0.0.1` (this machine only). |
| `--port PORT` | Port to listen on. Default `8000`. |
| `--open` | Open your browser once the server is up. |
| `--no-open` | Never open the browser. Packaged builds open one by default when they fall back to browser mode. |
| `--native` | Open a native app window instead of a browser tab. This is the default for packaged builds. |
| `--browser` | Force the browser instead of a native window, even in a packaged build. |
| `--reload` | Restart automatically when code changes. For development, source only. |

These work on the packaged program too, for example `CAIN-Keeper.exe --browser --port 9000`.

## Environment variables

| Variable | Meaning |
| --- | --- |
| `CAIN_KEEPER_DATA` | Use this folder for all saves instead of the default. See [Data and Backups](Data-and-Backups). |

## Using it from another device

By default the server only listens on `127.0.0.1`, so only the machine running it can reach it. Passing `--host 0.0.0.0` makes it reachable from other devices on your network (open `http://<this machine's address>:<port>` on the other device).

**There is no login or password.** Anyone who can reach that address can read and change your campaigns, so only do this on a network you trust.

## API docs

While the server is running, the JSON API is documented at `/api/docs`. Every sheet is loaded and saved as one document, so you can script against it with `curl` if you like. See [Architecture](Architecture) for an overview.

## Smoke test

`scripts/smoke_test.py` starts a packaged build on a spare port with a temporary data folder, checks a few pages and API endpoints, then shuts it down:

```
python scripts/smoke_test.py dist/CAIN-Keeper/CAIN-Keeper
```
