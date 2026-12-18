# Two Adventures

Two self-contained HTML canvas browser games, with a shared launch page.

- `index.html` — game launcher.
- `philly-fox/index.html` — original Philly Fox: Winter Run.
- `survive/index.html` — standalone Survive! Dragon Valley, based on the original in-chat prototype.

## Deploy

Extract the ZIP and upload its contents to any static hosting service (GitHub Pages, Netlify, Cloudflare Pages, or an ordinary web server). The root must contain index.html and both game folders. No installation, build command, dependencies, API keys, or backend are needed. Relative paths work on subdirectory deployments too.

To run locally, open index.html directly, or run `python3 -m http.server 8080` in this folder and visit http://localhost:8080.

## Play

Philly Fox: Space or click/tap to jump, P to pause.
Survive: WASD or arrow keys (or drag on touchscreens) to move. Space to dash, M to open the marketplace. Magic attacks automatically.

Best scores are stored locally in the browser when storage is available.
