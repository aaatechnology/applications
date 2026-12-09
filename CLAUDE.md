# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A static website (plain HTML + one CSS file, no build system, no JS, no tests) listing AAATechnologies' Android apps. Remote: `github.com/aaatechnology/applications`. The root `index.html` is the app listing; each app has a directory `<slug>/index.html` with its details page.

## Generator: `gen.py`

Almost every page here is **generated** by `gen.py`, not hand-written:

- `index.html` (listing), every `<slug>/index.html` (details page), and `assets/site.css` are all overwritten in full on each run. Edit `gen.py` (the `HEAD`/`FOOT` templates, the `APPS` list, the inline CSS string) rather than the output files, or the change will be lost on the next run.
- Every details page follows the File Manager layout: hero (icon, name, package, Play button), short description in bold, feature graphic, screenshots, What's New, About this app, Feature Videos (if `<slug>/videos/*.mp4` exist), Legal (links to whichever of `privacy_policy.html`, `terms.html`, `legal/privacy.html`, `legal/terms.html` exist).
- Paths are relative to `gen.py` itself, so run it from the repo root:
  ```sh
  python3 gen.py --fetch   # download Play listings, then build (needs network)
  python3 gen.py           # build only, from data/play.json
  ```
- `--fetch` saves each app's Play title, short description, description and What's New to `data/play.json`, the icon to `assets/icons/<slug>.png`, and the feature graphic and screenshots to `<slug>/images/feature-graphic.png` and `screenshot-NN.png`. Play rate-limits bursts (HTTP 429); `get()` retries with backoff.
- The description formatter drops a block starting "Feature graphic alt text" (and the block after it), a Play Console note left in the Key Loft listing.

Adding a Play Store app = add a `dict(pkg=..., slug=...)` to `APPS` and run `python3 gen.py --fetch`. Optional keys: `name` (display name when the Play title is cut short, as for Financial Calculator) and `images` (local feature graphic and screenshots with alt text instead of downloading; used by File Manager and File Manager Pro).

## Hand-written pages

Legal pages are **not** produced by `gen.py`; edit them directly. `<slug>/privacy_policy.html` and `<slug>/terms.html` use `assets/site.css`. `tamil-astrology/legal/` (`index.html`, `terms.html`, `privacy.html`, `style.css`) has its own stylesheet, separate from `assets/site.css`.

## Conventions

- Details pages link assets with `../` (root-relative depth is baked into the `root` template variable); listing uses no prefix.
- Shared footer: `© 2026 AAATechnologies · aaatech2014@gmail.com`.
- CSS uses `:root` color variables with a `prefers-color-scheme: dark` override; the font stack includes `Noto Sans Tamil` for Tamil text.

## Previewing

No build step — open `index.html` directly or serve the directory, e.g. `python3 -m http.server` from the repo root.
