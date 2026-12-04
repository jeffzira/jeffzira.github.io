# stream/

Online sangha practice page: a daily YouTube livestream (or a scheduled prerecorded video) alongside scanned chanting books that **auto-scroll** at chanting pace.

## Pages
- `video.html`: main page. YouTube iframe + chanting-book buttons + live visitor counter (`livecounter.theyosh.nl`). `onload="loadChantStuff(); loadVideo();"`.
- `index.html`: chanting books only (no video).

## Files
- `schedule.js`: `LIVESTREAM` global. `info.schedule` maps weekday → YouTube video id (or `null` = use the live channel stream). `info.videos` holds per-video `startOffset` / `durationInSeconds`. Start time is `startTimeInSeconds: 68400` (7pm **device-local** time; the UI label says PT). Prerecorded videos start at `?start=<seconds since 7pm>` so latecomers join "live". **To change the weekly schedule, edit `info.schedule` / `info.videos`.**
- `chantingBook.js`: `ChantingBook` global. Builds a W3.CSS modal per book, loads every page image (`chanting-book-<N>/<page>.png`, ids `"<book>-<page>"`), builds the table of contents, and on chant click shows only that chant's pages and starts autoscroll. TOC page labels subtract `START_PAGE_OFFSET = 9` (image number vs printed page number).
- `autoscrollchant.js`: `ChantAutoScroll` global. Scrolls the modal on a 20ms interval at a per-page speed derived from scroll data, moving `marginScrollMultiplier` (20x) faster through the blank bottom margin of each page. Assumes the reader's eye sits at 30% of the viewport (`presumedEyeHeightAsFractionOfPage`). The derivation is in the comment above `_fractionOfPageToScrollPerIntervalForPage`. `scrollTo` accumulates sub-pixel increments because browsers round `scrollTop`.
- `pageDataBook1.js` / `pageDataBook2.js`: `pageDataBook1` / `pageDataBook2` arrays (each array also has a `maxPages` property, used to load images):
  ```js
  { name, startPage, pages: [11, 12, ...],
    pageScrollData: [{ pageNum, pageTimeInSeconds, trueEndHeight, charactersOnPage, charactersPerSecond? }] }
  ```
  `trueEndHeight` = fraction of the page image that is text (0–1). If `pageTimeInSeconds` is null, the speed falls back to `charactersOnPage / charactersPerSecond`.
- `styles.css`: shared styles. `chanting-book-1/` (155 images) and `chanting-book-2/` (90 images) hold the scans. If you add pages, update `pageDataBookN.maxPages` at the bottom of the data file.
- `dhamma/`: images from a removed "Dhamma of the day" feature. Currently unreferenced.

## Gotchas
- Autoscroll history was painful, especially on iOS (touchmove/wheel listeners were tried and removed). Test scroll changes on an actual phone or mobile emulation, and keep the top spacer (`spacer<N>`) approach that fixed alignment.
- `video.html` reloads on focus if the date changed, and at stream start time.
- Weekday detection uses `toLocaleDateString(undefined, {weekday:'long'})`, which breaks in non-English locales.
