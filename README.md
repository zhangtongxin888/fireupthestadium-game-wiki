# Fire Up the Stadium Wiki

Unofficial English Steam guide for **Fire Up the Stadium** (AppID 5563270, DNN Interactive) on fireupthestadium-game.wiki. Not the separate Roblox game of the same name.

Toolkit: game-wiki-site-builder 0.1.0, commit 374b7d1778d399d1bd03fd6b3756188bd970ae27. Source files live at the repository root (`content/`, `site/`, `data/`, `research/`, `qa/`, `out/`, `run-log.json`). `RESEARCH.md` lists every verified fact with its source.

Build: `python3 /workspace/game-wiki-site-builder/scripts/build.py . --strict`
Check: `python3 /workspace/game-wiki-site-builder/scripts/check.py --out out`
Render check: `python3 qa/shots.py http://127.0.0.1:8793` (serve `out/` first)

Ads are pending. Nothing here is deployed or pushed.
