# Spiral-style AI video library (research only)

Breakdowns of "spiral-style" AI videos (spiral / zoom / morph transitions, loops).
Read-only research: nothing here is ever posted or used to interact with X or any platform.

## Layout
- `videos/` – source videos as `<slug>.mp4` (multi-video posts: `<slug>-1.mp4`, `<slug>-2.mp4`, ...),
  plus `<slug>.meta.json` (verbatim post metadata), `<slug>.ffprobe.json`, and `raw/` (raw API/yt-dlp responses).
- `frames/<slug>/` – extracted frames named by timestamp (`tSSS.sssS.jpg`), `contact.png` contact sheet,
  `scene_cuts_0.3.txt` (ffmpeg scene detection), `first_frame.png` / `last_frame.png`, `analysis.txt`.
- `breakdowns/<slug>.md` – per-video breakdown (shots, transitions, techniques, tools/prompts if stated).
- `patterns.md` – cross-video patterns and reusable techniques.

Slug convention: `<author-handle-lowercase>-<post-id>`, e.g. `soveyx-2100188727741968522`.
