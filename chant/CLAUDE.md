# chant/

Mobile chant reader. A random chant (or `?chantId=N`) is revealed one word at a time: **tap** the button to add the next word, **long-press** (250ms) to auto-advance every 100ms. At the end there's a "Dedicate Merit" button (fade/shrink animation via `#fill.close`), then "Continue" (loads another random chant) and "Settings".

## Files
- `index.html`: all app logic inline (jQuery, inside `$(document).ready`).
- `directory.js`: the global `Directory` array of chants `{id, types, title}` plus the `CHANTTYPE` enum (`pali, english, chinese, metta, mantra, sanskrit, translated`).
- `texts/<id>.txt`: chant text, one line per displayed line. Words are split on spaces **and hyphens** (`/[ \-]+/`).
- Vendored, don't edit: `js.cookie.js`, `fastclick.js`, `longclick.js` (jQuery long-press plugin). `js.cookie.js` is also used by `../breathe/`.

## Adding a chant
1. Add `texts/<next id>.txt`.
2. Add an entry to `Directory` in `directory.js`. **`?chantId=N` indexes as `Directory[N-1]`**, so ids must stay contiguous and in order.
3. Don't end a text file with blank lines (the empty-line handling in `fireNextWord` can misbehave at end of file).

`10.txt` and `11.txt` exist but are commented out of `Directory`.

## Settings
`?settings=1` shows checkboxes (Pali / Chinese; English is always on), saved as JSON in the `settingsJson` cookie. `getRandomChant()` picks chants whose `types` include an enabled language.

## Gotchas
- Text is loaded with `$.get("texts/...")`, so you need a local HTTP server (not `file://`).
- Long-pressing the chant text itself triggers a hidden "refresh page?" confirm.
