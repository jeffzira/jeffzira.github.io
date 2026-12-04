# chant-karaoke-generator/

> **Status: dead.** The Airtable integration no longer works (see Known issues). It may be revived later. Don't spend effort on small fixes unless asked; revival would start with replacing the Airtable backend/auth.

Lets users upload a recording of a chant, tap words as they're sung to record timings, and play back recordings with karaoke-style word highlighting. Data lives in **Airtable**.

## Files
- `index.html`: creation flow. `onload="loadChantIndex()"`.
- `chantList.html`: playback of submitted chants. `onload="loadUserGeneratedChants()"`.
- `scripts.js`: all logic for **both** pages (shared globals: `audioElement`, `chantTextElement`, `selectedChantData`).
- `airtable.js`: vendored browserified Airtable SDK (exposes `require('airtable')`). Don't edit.
- `assets/css/main.css` and Gentium fonts. The `.mp3` in this folder is a sample recording.

## Creation flow (index.html)
1. Fetch chant texts from base `appXFAnZ3HgMCsYs4`, table `chant_types` (`Name`, `text`).
2. The user uploads audio through an embedded Airtable form (`shru3Iy9k4JHyBIAJ`, prefilled `chant_type`).
3. List rows from base `appzQalaTVDxWFNUa`, table `audio_uploads`, that have `audio_file` but no `fulltext` yet. The user picks one.
4. The user clicks words while the audio plays (`wordClickedForKaraokeBuilder` records `time`).
5. "Review": `cleanAndBackfillPoints()` linearly interpolates `startTime`/`endTime` for untagged words. `syncTextToAudio()` adds `VTTCue`s on a metadata text track to highlight words.
6. "Submit": updates the row with `email`, `chant_type`, `data` (JSON of `wordTimePoints`), `fulltext`.

`wordTimePoints` format: `[{word, index, time?, startTime, endTime}, ...]`. Text is split by `getWordsAndSplitTokens()` into words + whitespace tokens so the original formatting can be rebuilt as `<span id="word{i}">`.

## Playback (chantList.html)
Lists complete `audio_uploads` rows. Two modes: yellow highlight (`clickedButtonYellowDemo`) or scroll-into-view (`clickedButtonScrollDemo`). Clicking a word seeks to it.

## Known issues
- **Auth is a hardcoded legacy Airtable API key** (`key...`) in `scripts.js`. Airtable retired API keys in Feb 2024, so **all Airtable calls fail now**. A fix needs a Personal Access Token, which shouldn't be committed to a public repo; a small proxy would be required for writes.
- `.idea/` is partially gitignored (`*.iml`, `*.xml`).
