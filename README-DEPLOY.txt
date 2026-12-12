Doki Doki Exit Music: Redux 1.1 - Web build (Ren'Py 7.4.11.2266 / RenPyWeb)
=============================================================================

This directory is a complete, self-contained RenPyWeb site. index.html and
every asset it needs sit side by side; no server-side logic is required.

Contents
--------
  index.html            loader page (title: "Exit Music Redux")
  index.js/.wasm        engine runtime (single-threaded; no COOP/COEP needed)
  pyapp.* pythonhome.*  precompiled app + Python 2.7 stdlib
  game.zip              scripts + engine + UI + fonts + characters/*.chr
                        + per-image 1/32 placeholders + remote file index
  game/**               2094 files streamed on demand (progressive download)
  .nojekyll             disables Jekyll processing on GitHub Pages
  README-DEPLOY.txt     this file

Quick test (any static file server will do; wasm MIME must be correct):
  python3 <patch-pack>/tools/serve_web.py . 8000
  open http://127.0.0.1:8000/

Deploy to GitHub Pages
----------------------
  1. Create a repository (or use an existing one); make it public if you
     want the free <user>.github.io/<repo>/ URL.
  2. Push the CONTENTS of this directory to the branch GitHub Pages serves
     (Settings -> Pages -> Build and deployment -> Branch). Keep .nojekyll.
     Do NOT use git lfs for these files - GitHub Pages does not serve LFS
     objects.
  3. Limits (already satisfied by this build): 100 MB per file (hard),
     1 GB per site (soft). Largest file here: 13.3 MB; total ~755 MB.
  4. If you ever rebuild and game.zip exceeds 90 MB, split it first with
     tools/split_game_zip.py from the emr-web-patch-pack.

Playing
-------
  First visit shows a click gate ("Click anywhere to start") - that click
  unlocks browser audio. Saves and persistent data live in the browser's
  IndexedDB (/home/web_user/.renpy) and survive reloads; clearing site data
  erases them. The context menu (top-left) can export/import saves as zips.

Credits
-------
  Exit Music: Redux - Wretched Team (2021), mod audited & adapted with
  permission-free fan use under Team Salvato's IP Guidelines for DDLC mods.
  Ren'Py / RenPyWeb - Tom Rothamel & contributors (LGPL).
  Base game assets: Doki Doki Literature Club 1.1.1 (Team Salvato) - a copy
  of the base game is required to run the desktop version of this mod.
