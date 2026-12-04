# breathe/

"10 Breaths": a single-page mobile breathing app (`index.html`, all logic inline, jQuery + Underscore from CDN). Black background, white fading text.

## Flow
1. Intro instructions fade in/out in sequence (`instructions` array + nested `setTimeout`s in `$(document).ready`).
2. The user drags **down** while breathing in and **up** while breathing out. Touch/mouse Y position drives the background color (`maxDistance = 180`px).
3. Direction changes are detected by `isOppositeDirection()` from a short history of Y distances. Each completed in/out cycle increments `breathCount`.
4. "N breaths" messages appear at `notifyCounts = [1,3,6,10]`.

## Gotchas
- Loads `../chant/js.cookie.js` via a relative path, so it depends on the sibling `chant/` folder. `getSettingsFromCookie` was copied from chant and is largely unused here.
- Handles both touch and mouse events (`getYPos` handles both). Test on mobile emulation as well as desktop.
