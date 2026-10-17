# Done

## 2026-10-17 — Audio: OST ↔ shuffle player handover

- Root cause: the intro OST (`#ost`, Dazed) and the shuffle (`#shuffle-audio`) are separate elements, and the player bar only read/wrote shuffle state.
- Added `introPending` (bar presses inert during the VCR insert) and `ostInControl` (Play pauses/resumes Dazed instead of starting a track).
- Bar now shows `now playing: Dazed` / `paused: Dazed`; on OST end it returns to `shuffle` / `play`.
- Prev/Next are inert while Dazed owns the bar.
- Dazed is excluded from the shuffle order in `showShufflePlayer`; the ambient loop was never in `window.SONGS`.
- YouTube interruption clears OST ownership; after `releaseVideo` the bar is idle and Play starts the shuffle.
- Existing ambient bed (`assets/sfx/loop_roomTone.mp3`) already started when the OST ended; untouched.
- Verified in headless Chromium: VCR lock, pause/resume, skip lock, OST end → idle + bed, shuffle (11 tracks, no Dazed), video stop/release.

## 2026-10-17 — Audio: Next skips Dazed

- Only `shuffleNext` changed: while `ostInControl`, clear it, hard-pause `#ost`, then load/play at `shufflePos = 0`.
- Skip lands on the same first shuffle track as pressing Play after a natural end; normal Next still advances one position.
- Prev stays inert during Dazed; `introPending` still ignores skips during the VCR insert.
- Existing tracker cuts the room tone (`stopRoomTone`, 180 ms fade) when the shuffle starts; no new audio code.
- Verified: skip while playing/paused, VCR inert, Prev/Next after skip, natural end unchanged, never `#ost` + `#shuffle-audio` at once.
