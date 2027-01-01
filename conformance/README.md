# Conformance songs

Small songs, each testing one thing, with the notes each one plays. [How a song plays](../spec/playback.md) explains them.

Each `<name>.ode` has a `<name>.json`:

```json
{ "about": "…", "quarterNotesPerBar": 4, "bars": 1, "seconds": 2, "loops": true, "seed": 0,
  "stems": { "a": [ { "at": 0, "end": 0.25, "lane": "hat", "velocity": 100 } ] } }
```

`at` and `end` are in quarter notes from the top of the song. `key` is a MIDI note, `lane` a drum. `glide` is the seconds a note takes to slide in. Times are rounded to 0.0001 and velocities to 0.1. Match times to about 0.001 and velocities to 1.

- `refused.json`: songs to refuse, each with the line its fault is on.
- `voicings.json`: chords as `tones [all]` in octave 3, and `smooth` over six chords in a row.
- `draws.json`: values of `draw` and `stream`.

The songs use `piano`, `violins`, `cello` and the `analog` kit, and nothing depends on how those sound.

A reader that plays every song here and refuses every song in `refused.json` reads this version of Ode.

These files are under the [MIT license](../LICENSE-CODE).
