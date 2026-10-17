# Questions

## Answered — 2026-10-17 audio fix

- **Label while Dazed plays?** `now playing: Dazed`; mirrored as `paused: Dazed` when paused.
- **Prev/Next during the OST?** Prev stays inert; Next now skips Dazed into the shuffle.
- **Play after a YouTube interruption?** Starts the shuffle; Dazed is not resumed.
- **Is the shuffle order ready when Dazed plays?** Yes — built in `showShufflePlayer` on entry (11 entries), never empty.
- **Where does a skip land?** `shufflePos` stays 0, the same first track Play would pick after a natural end.

## Open

- Pausing Dazed with the bar button also lets the ambient bed fade in (existing `trackAudio` behavior), not only a natural end. Confirm whether that is wanted.
