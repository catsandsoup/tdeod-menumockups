# Test Drive: Eve of Destruction — Interactive Game UI Showcase

A live, browser-playable, controller-first UI showcase uniting every UI screen from the native C++20 / Vulkan / Metal PC remaster ([`catsandsoup/eod-recomp`](https://github.com/catsandsoup/eod-recomp)), streaming live mod catalogs & hero art directly from [`catsandsoup/eod-mods`](https://github.com/catsandsoup/eod-mods).

## Highlights
- **Unified Play Hub (`modules/unified_ui/`)**: Home, Career, Quick Race, Multiplayer, 128-Player Lobbies, Host Migration, Settings, Controller Remap, 100%–200% Accessibility Text Scaling, Pause, Results, and Replay.
- **Live Workshop CDN (`modules/workshop/`)**: Streams all 39 live mods and hero artwork directly from `https://catsandsoup.github.io/eod-mods/catalog.json` (with automatic `raw.githubusercontent.com` mirror fallback).
- **Paint Shop & 3D WebGL Garage (`modules/paint_shop/`, `modules/garage_3d/`)**: Interactive 6-angle vinyl placement + real-time Three.js PBR showroom with 6 Paint Shop material finishes (`Gloss`, `Matte`, `Metallic`, `Pearl`, `Chrome`, `Weathered`) and 4 lighting rigs.
- **Built-In QA Parity Drawer**: Side-by-side reference captures from `docs/mockups/main_menu/built/` and a 10-domain Pass/Fail acceptance matrix.

## Host Free on GitHub Pages (3 Steps)
1. Create a new public GitHub repo (e.g. `eod-ui-showcase`).
2. Push this folder to `main`:
   ```bash
   git init && git add . && git commit -m "Initial EOD UI Showcase"
   git branch -M main
   git remote add origin https://github.com/catsandsoup/eod-ui-showcase.git
   git push -u origin main
   ```
3. In **Settings → Pages**, set **Source** to **GitHub Actions** — `.github/workflows/pages.yml` deploys automatically to `https://catsandsoup.github.io/eod-ui-showcase/`.
