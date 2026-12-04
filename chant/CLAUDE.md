# chant/

Mobile chant reader. With no `?chantId`, the start screen is a plain list of chant titles (`showPicker()`: gray "random" at the top, gray "Settings" at the bottom). Tapping one goes to `?chantId=N`, where the chant is revealed one word at a time: **tap** the button to add the next word, **long-press** (250ms) to auto-advance every 100ms. At the end there's a "Dedicate Merit" button (fade/shrink animation via `#fill.close`), then "Continue" (back to the list) and "Settings". Keep the UI minimal: plain text links, no extra chrome.

## Files
- `index.html`: all app logic inline (jQuery, inside `$(document).ready`).
- `directory.js`: the global `Directory` array of chants `{id, types, title}` plus the `CHANTTYPE` enum (`pali, english, chinese, metta, mantra, sanskrit, translated`).
- `texts/<id>.txt`: chant text, one line per displayed line. Words are split on spaces **and hyphens** (`/[ \-]+/`).
- Vendored, don't edit: `js.cookie.js`, `fastclick.js`, `longclick.js` (jQuery long-press plugin). `js.cookie.js` is also used by `../breathe/`.

## Adding a chant
1. Add `texts/<next id>.txt`.
2. Add an entry to `Directory` in `directory.js` (list order = picker order). Chants are looked up by `id` (`findChantById`), so gaps are fine, but **never reuse or renumber an id**, because `?chantId=N` links may be bookmarked. Unknown ids fall back to the list.
3. Don't end a text file with blank lines (the empty-line handling in `fireNextWord` can misbehave at end of file).

`10.txt` and `11.txt` exist but are commented out of `Directory`.

Text style for new chants: Pali written without diacritics. Pali+English chants put the full Pali first, then the full English. Translations are plain and original, not copied from copyrighted chanting books.

## Settings
`?settings=1` shows checkboxes (Pali / Chinese; English is always on), saved as JSON in the `settingsJson` cookie. `getAllowedChants()` filters both the list and "random". A chant is hidden only if every settings-controlled language it has (pali/english/chinese) is off, so chants in other languages (e.g. sanskrit) always show.

## Gotchas
- Text is loaded with `$.get("texts/...")`, so you need a local HTTP server (not `file://`).
- Long-pressing the chant text itself triggers a hidden "refresh page?" confirm.
