# jeffzira.github.io

A GitHub Pages site (served from `master`) holding several small, independent web projects, one per top-level folder. Most are mindfulness/chanting tools. Each folder is served at `https://jeffzira.github.io/<folder>/`.

| Folder | What it is |
|---|---|
| `breathe/` | "10 Breaths": drag down/up on screen to follow your breath, counts breaths |
| `chant/` | Tap/hold-to-reveal chant reader, one word at a time, from text files |
| `chant-karaoke-generator/` | **Dead (may be revived).** Tag word timings against chant audio, store/playback via Airtable |
| `dissolve/` | Type a feeling, then blur/unblur it with In/Out breath buttons |
| `stream/` | Livestream/prerecorded YouTube page + auto-scrolling chanting-book images |
| `birthday/` | One-off birthday greeting pages (CSS animation) |

Each folder has its own `CLAUDE.md` with project-specific details.

## Development

- **No build step, no package manager, no tests.** Plain HTML + vanilla JS/jQuery, loaded with `<script>` tags. Do not add bundlers, npm, or frameworks unless asked.
- **Run locally** with a static server from the repo root (needed because some projects `fetch`/`$.get` local files, which fails over `file://`):
  `python3 -m http.server 8000`, then open `http://localhost:8000/<folder>/`.
- **Deploy** = push to `master` (GitHub Pages runs Jekyll; `_config.yml` excludes the `CLAUDE.md` files from the published site, so add new projects' `CLAUDE.md` there). Paths must stay **relative** (pages live in subfolders; don't add `<base>` tags or root-absolute `/` paths).
- Projects are independent. Don't share code between them, except that `breathe/` loads `../chant/js.cookie.js`. Moving or renaming that file breaks breathe.

## Conventions

- Mobile-first, mainly used on iPhone: `apple-mobile-web-app-capable` meta tags, `apple-touch-icon.png` per folder, touch + mouse event pairs (`touchstart mousedown`, `touchend mouseup`). Keep both event types working.
- Third-party libs come from CDNs (jQuery 2.2.0, Underscore 1.5.2, W3.CSS) or are vendored copies. **Don't edit vendored files**: `chant/js.cookie.js`, `chant/fastclick.js`, `chant/longclick.js`, `chant-karaoke-generator/airtable.js`.
- Code style is loose and inconsistent across projects (tabs vs spaces, `var` vs `const`). Match the surrounding file rather than reformatting.
- `.idea/` folders are JetBrains IDE config. Ignore them.
- Large binary assets (PNGs, MP3s) are committed directly. Avoid adding more large media without asking.
