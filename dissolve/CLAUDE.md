# dissolve/

Two small experimental pages for working with a difficult feeling. Each is self-contained (inline CSS/JS, jQuery + Underscore from CDN) and starts with a `prompt("What are you feeling?")`.

- `index.html` ("Feeling"): shows the user's text. Holding **In** plays a CSS `blur` keyframe animation on it; holding **Out** plays `unblur`. Releasing either adds `.paused` (`animation-play-state: paused`), so the blur level tracks how long you hold.
- `phrases.html` ("Responding"): cycles through kind phrases ("I breathe with you", ...) as a button over `background.JPG`. Holding the button un-pauses a blur animation on the background (`#bg`). Phrases auto-advance on timers in `nextPhrase()`. Touch events only (no mouse handlers), so test with mobile emulation.

Animations use `-webkit-` prefixed keyframes/filters. Keep the prefixes for iOS Safari.
