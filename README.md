# NESEMU

NES emulator with 4 games: Super Mario Bros., Super Mario Bros. 3, Mantle, Famidash.

## Play it

- GitHub Pages: https://xerohour.github.io/nesemu/ (currently down — GitHub's Pages builds are wedged, see below)
- Temporary mirror: https://raw.githack.com/xerohour/nesemu/main/index.html

Source: https://madewithpocket.com/p/GAuQRQ85r
Creator: @xerohour

Extracted with pocket-extractor (no sign-in, no deploy). Single self-contained app.html (300209 bytes) + 5 localised asset(s) (1963638 bytes) under assets/.

site/index.html is the deployable page: every external asset URL has been replaced with a relative assets/... path, and no fbcdn/fbsbx/scontent reference remains.

iCCP colour profiles were stripped from 5 PNG(s) (decoded pixels verified identical with Pillow) so the coded-PNG pixel checks pass on colour-managed phone browsers.

## Status

Deployed to GitHub Pages, but the Pages build has been stuck since 2026-12-02 — GitHub's Pages/Actions backend is not starting builds (every build sits on "building" then errors with a generic "Page build failed", and Actions runs fail at startup with zero jobs), despite the status page saying the incidents are resolved. The files in this repo are complete and verified; the site will go live at the GitHub Pages URL above as soon as GitHub's builders recover.
