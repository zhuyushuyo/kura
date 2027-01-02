# Kura: rules for working in this repository

**This repository is public.** Anyone can read what is committed, and what is written in its Issues and pull requests.

## Where this stands (plan v1.1)
- The owner's plan for all the work is in another repository, which is private: in the Claude app, the project's
  instructions say where. Its name, and the owner's other private work, are not written here.
- Stick to the plan: when a request does not fit it, do not reinterpret it; say so and ask the owner.
- This repository: one app. What concerns only Kura stays here (`CHANGELOG.md`); decisions across apps go to the plan.

Kura (蔵) is the owner's personal PyQt6 app that saves videos (YouTube and the other sites yt-dlp can read) with
subtitles, transcripts and citations, and keeps them in a library that can be searched. It runs on Windows and macOS.

## Read first
- `README.md` (Japanese, an English summary at the end): what the app does and where it keeps its files.
- `CHANGELOG.md`: what each version changed and why.

## What must not change without the owner
- **Guest by default.** Signing in is the owner's own act, on the site's own page. The app never asks for or stores a
  password, and never automates a sign-in, a consent page or a bot check.
- **Cookies** of the built-in browser go to yt-dlp in memory (`core/cookies.py`). They are never written to a file, the
  settings, the library or a log, and an error report goes through `scrub` in `core/errors.py`.
- **The built-in browser** keeps its sandbox, and camera, microphone, location and notifications stay refused.
- **The waits between downloads** stay on by default.
- **Nothing is overwritten.** A name that is taken gets ` (2)`. Unfinished files stay in the work folder of the computer;
  only finished files are moved to the save folder, which may be on Google Drive.
- **The library and the queue** (`library.db`) and the settings of an earlier 3.x must still open.
- What the app fetches by itself: yt-dlp, yt-dlp-ejs, Deno, and ffmpeg when the owner asks. Nothing
  else without being asked.

## Data and privacy
- No real cookie, account, settings file, library, log or saved video in the repository, an Issue, a commit, a pull
  request, a test or a picture. Tests make their own videos with ffmpeg and serve them from this computer.
- Settings, library, browser profile, logs and the work folder live in a folder of each computer (`kura/paths.py`),
  never in the clone. Tests use the `kura_home` fixture, so that none can reach the real ones.
- Code lives on GitHub only, never in Google Drive.

## Layout
- `kura/core/` never imports Qt: `urls` → `engine` (`DownloadJob`: one video to its finished files) →
  `postproc`, `transcode`, `subtitles`, `naming` → `library`. `presets` says what to fetch and what to make. `errors`
  turns a message into a kind; its texts are `err.<kind>.title` and `.advice` in `i18n.py`. `tools` and `updater` find
  and renew ffmpeg, Deno and yt-dlp.
- `kura/ui/`: `main_window`, `browser_page` with `download_panel`, `queue_page` with `queue_manager`, `library_page`,
  `settings_page`, `dialogs`, `web` (the browser), `workers` (threads), `theme`.
- Utsushi began as a copy of this engine: a fix that both need goes into both repositories.

## How to work
- One branch and one pull request per piece of work; the owner merges. Never push to `main`.
- Run `QT_QPA_PLATFORM=offscreen python -m pytest -q` before pushing (`requirements.txt` and `pytest`; under a minute).
  The tests of the engine need ffmpeg and are skipped without it: say so if they were. GitHub runs the
  tests on Linux for every pull request (`.github/workflows/tests.yml`), and on Windows and a Mac by hand or on a version
  tag (`tests-windows-mac.yml`): start those two when a change touches files, paths, downloads or the screens.
- After a change to a screen, look at it without a display: `QT_QPA_PLATFORM=offscreen`, build the window as
  `tests/test_ui_smoke.py` does, then `grab().save(...)`, light and dark.
- A version = `kura/__init__.py` and `pyproject.toml` + a section at the top of `CHANGELOG.md`. The owner makes the tags.
- A new dependency goes into both `requirements.txt` and `pyproject.toml`.
- Say plainly what was not verified. Claude's environment is Linux and reaches no video site; the owner tries those.

## Building from an Issue (the owner's Build runner)
- The runner keeps a clone with its own `.venv` (`pip install -r requirements.txt pytest`) and runs
  `python -m pytest -q` at the root with `QT_QPA_PLATFORM=offscreen`, before and after the change. No test may need the
  network or the computer's default text encoding (give `encoding="utf-8"`).
- Claude can run only pytest there: say in the pull request that the screens were not looked at.
- Do what the Issue's "Done when" says, and no more. A version only when the Issue says so. The pull request says
  `Closes #N`.

## Conventions
- **Screen texts** go through `tr()` (`kura/i18n.py`, Japanese and English side by side).
- **Colours** are in `kura/ui/theme.py`, light and dark, and nowhere else.
- Settings apply when they are changed. Long work runs in a thread; the window must not freeze.
- Code and comments in English, comments say why. The README is in plain Japanese with an English summary.
