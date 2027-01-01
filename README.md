<img src="assets/ode.svg" alt="The Ode logo, an orange O drawn in lines" width="88" height="88">

# Ode

Ode is an open, plain text language for music. A song says its tempo, key, form and chords, then what each instrument plays, where it plays and how loud it is. People can read it, programs can check it, and the same text always means the same notes.

This is the spec for **Ode 0.14.0**.

```ode
ode
title "first loop"
tempo 120
key c minor
form loop 4
chords [Cm7 | Abmaj7 | Fm7 | G7]

stem drums: club {
  kick  [x... x... x... x...]
  snare [.... x... .... x...]
  hat   [..x. ..x. ..x. ..x.]
}

stem bass: fmbass {
  rhythm [x..x ..x. x... x.x.]
  tones  [root]
  octave 2
}

mix {
  drums 0db
  bass  -4db
}
```

## Read the spec

| page | what it covers |
|---|---|
| [Ode on one page](spec/reference.md) | All of it, kept short. Start here. |
| [The language](spec/language.md) | The whole song: the plan, form, chords, stems, arrange and mix tables, lyrics. |
| [Rows and settings](spec/rows-and-settings.md) | What goes inside a stem, and the limits of every number. |
| [Grammar](spec/grammar.md) | The formal grammar, for writing a reader. |
| [How a song plays](spec/playback.md) | Which notes a song makes, when, how long and how hard. |
| [Changelog](CHANGELOG.md) | Every version of Ode. |

The pages are also on [docs.songco.de](https://docs.songco.de/ode/), with a guide to [writing your first song](https://docs.songco.de/ode/write-by-hand/).

## Build a reader

1. Read the [grammar](spec/grammar.md) and [how a song plays](spec/playback.md).
2. Run the songs in [`conformance/`](conformance/). Each `.ode` file has a `.json` beside it with every note it should play.
3. Refuse every song in `conformance/refused.json`, and you read Ode 0.14.

What a sound is like is up to you. Ode says which notes play and what was asked for, and each engine has its own sounds.

## Write Ode with an assistant

[`skills/ode/SKILL.md`](skills/ode/SKILL.md) is a skill for AI assistants. It tells one how to look up this spec and what Ode's errors mean, and it's the one in Songcode's own plugin.

## Hear a song

[Songcode](https://songco.de) plays Ode in the browser and writes it from a prompt. Its Studio is where the language comes from.

## Change it with us

We opened Ode so that anyone can build with it, and so that it can grow into something that works for more people than us. Ideas, questions and fixes are welcome. [Contributing](CONTRIBUTING.md) says how a change gets in. Songcode maintains Ode and reviews every change.

## License

Free to use, for anything, with credit.

- The spec's text is under [CC BY 4.0](LICENSE).
- The test songs, examples, skill and code blocks are under the [MIT license](LICENSE-CODE).
- [Credit](ATTRIBUTION.md) has the exact lines to copy, and the one thing we ask of software that reads Ode.

The Ode logo and the Songcode name and logos aren't covered by either license.

Copyright © 2026-2027 Songcode.
