# Building and Releasing

Packaged builds are made with [PyInstaller](https://pyinstaller.org/) and wrapped into installers by the GitHub Actions workflows.

## The workflows

Three thin per-platform workflows each call one shared reusable workflow:

| Workflow file | Runner | Label |
| --- | --- | --- |
| `release-windows.yml` (`Package · Windows`) | `windows-latest` | `windows-x64` |
| `release-macos.yml` (`Package · macOS`) | `macos-latest` (Apple Silicon) | `macos-arm64` |
| `release-linux.yml` (`Package · Linux`) | `ubuntu-latest` | `linux-x64` |

All three call `build-package.yml`. They run on every push to `main`, every pull request, every `v*` tag, and from the **Run workflow** button.

### What the shared job does

1. Installs Python 3.12, `requirements.txt` and PyInstaller. On Linux it first installs the GTK/WebKit development and runtime packages that pywebview's GTK backend needs.
2. Works out the version (the tag, or `dev-<short sha>` for an untagged commit) and **writes it into `VERSION`** before building, so a packaged build always reports the version it was actually built from.
3. Builds with `pyinstaller cain_keeper.spec`.
4. Runs `scripts/smoke_test.py` against the built program. It uses `--browser --no-open`, because CI runners have no display.
5. Zips the build (with the README and LICENSE) and uploads it as a workflow artifact. This is the portable download.
6. Builds the platform **installer** from the same output and uploads it too:
   * **Windows:** [Inno Setup](https://jrsoftware.org/isinfo.php), installed with Chocolatey, compiling `installer/windows.iss`.
   * **macOS:** `hdiutil` wraps the `CAIN Keeper.app` bundle into a `.dmg` with an Applications shortcut.
   * **Linux:** an AppDir (`installer/appimage/AppRun` and `.desktop`, plus the icon) is packed with `appimagetool`.
7. On a `v*` tag, attaches the zip and the installer to the GitHub Release.

### Release assets

Per platform, each release gets:

| | Zip | Installer |
| --- | --- | --- |
| Windows | `CAIN-Keeper-<version>-windows-x64.zip` | `CAIN-Keeper-Setup-<version>-windows-x64.exe` |
| macOS | `CAIN-Keeper-<version>-macos-arm64.zip` | `CAIN-Keeper-<version>-macos-arm64.dmg` |
| Linux | `CAIN-Keeper-<version>-linux-x64.zip` | `CAIN-Keeper-<version>-linux-x64.AppImage` |

The asset names matter: `updater.py` picks the right download by matching the platform text (`windows-x64`, `macos-arm64`, `linux-x64`) and the file type. Keep this naming if you change the workflows.

### Release notes and uploads

* Only the Linux job is allowed to generate release notes (`release_notes: true`). Otherwise each of the three parallel jobs would append its own copy. A release you create by hand on the GitHub website keeps your own title and notes.
* Uploads go through the `gh` CLI with a retry loop, because large uploads occasionally hit a transient "Headers Timeout Error" from the Releases API.

## Cutting a release

Either publish a release on the GitHub website with a new `v*` tag (your notes are kept and the assets arrive a few minutes later), or push a tag and let the Linux job create the release with generated notes:

```
git tag v1.3.0
git push origin v1.3.0
```

## Building locally

```
pip install -r requirements.txt pyinstaller
pyinstaller --noconfirm --clean cain_keeper.spec
python scripts/smoke_test.py dist/CAIN-Keeper/CAIN-Keeper     # .exe on Windows
```

The output is `dist/CAIN-Keeper/`, plus `dist/CAIN Keeper.app` on macOS. The installers themselves are only built in CI.

## The PyInstaller spec

`cain_keeper.spec` does the following:

* bundles `templates/`, `static/`, `VERSION` and `assets/icons/`
* collects the submodules of uvicorn, anyio, starlette, fastapi, jinja2, python-multipart and pywebview by name, since they are imported dynamically
* sets the executable icon (`.ico` on Windows, `.icns` on macOS)
* on macOS, also builds a `CAIN Keeper.app` bundle whose version comes from `VERSION`
* leaves `console=True`, so the server log is visible next to the app window

The `data/` folder is deliberately not bundled. The app creates it on first launch.

## Icons

`scripts/generate_icons.py` redraws the app icon (the same dark square and red triangle as the page favicon) and writes `assets/icons/icon.ico`, `icon.icns`, `icon.png` and `icon-1024.png`. It needs Pillow (`pip install pillow`), which is not a runtime dependency.

## Code signing

Nothing is code-signed or notarized. That is why Windows SmartScreen and macOS Gatekeeper warn on first launch (see [Installation](Installation)).

## The Gitea macOS workflow

`.gitea/workflows/release-macos.yml` is a flattened Gitea Actions version of the macOS job for a **self-hosted Apple Silicon Mac runner**. It runs on the runner's `macos` label, builds in a venv from a python.org Python 3.12, and creates releases and uploads assets through Gitea's API with `curl` instead of `gh`. It attaches the zip and the `.dmg`. See the comments at the top of that file for the runner requirements.
