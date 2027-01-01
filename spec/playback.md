# How a song plays

Which notes a song makes, when, how long and how hard. It's for anyone writing a reader that should agree with Songcode note for note. To write songs, you don't need this page.

It says nothing about what a sound is like. That is each engine's own.

The songs in [`conformance/`](../conformance/) each have the notes they play beside them. Where this page and a conformance file disagree, the file is right.

## Time

Work in exact fractions of a bar, and turn them into seconds last.

- A beat is a quarter note. In 6/8, 9/8 and 12/8 it is a dotted quarter.
- Bars a second = `tempo × beat in quarters ÷ quarters in a bar ÷ 60`.
- A step row with `n` marks in a bar makes each mark `1/n` of the bar. In a meter of `a/b`, `n` may be 1, `a`, `2a`, `3a`, `4a`, `6a` or `8a`, `a/2` when `a` is even, `a/4` when `a` divides by 4, 3 or 6 in any meter with 4 on top, and `a/3` or `2a/3` in 6/8, 9/8 and 12/8.
- A row of several bars loops, counted from the start of the section, or of the block it is written in. An arrange mark that brings a stem in late starts the count where the stem comes in.
- `cycle 1/16` writes the run out until it meets the bar line again, 16 bars at most.
- `-` at the start of a bar goes on holding the last note of the bar before, when that note reached the bar line.

**The order things happen to a note's time.** Two readers only agree note for note when they follow it:

1. Where it is written, in its bar.
2. `halftime`, `doubletime`, then `shift` (in steps of the row, 16ths in a line, going round the bar), then `reverse`, then `ratchet`.
3. `chance`, `humanize` and `loose` are drawn for that place.
4. `swing`, for the start and for the written end.
5. `length`.
6. `feel`, then `behind`, `ahead`, `loose` and `strum` added together. Each moves the start and the end alike.
7. A start never goes before the top of the song.

**Swing.** The percent is where the second of each pair lands, as a share of the pair. Pairs are 16ths, or 8ths with `8ths`. Inside a pair the time is stretched in two straight pieces: `x < 0.5 → x × r/0.5`, otherwise `r + (x − 0.5) × (1 − r)/0.5`. It moves only places that sit on a halving of the pair (1/2, 1/4 and on to 1/64). A triplet stays where it is.

**Feel.** The list is the even steps of one beat. A note that starts on one of those steps, before swing, moves by that step's time. Any other note stays. `straight` keeps a stem off both swing and feel.

**Blocks.** Where blocks overlap, each row and setting is taken from the strongest block that has it: `last … into`, then `bar … of`, then `in`, then the stem. Between two of the same kind, the later one wins. A `line` in a block takes over from the stem's `rhythm` and pitches there, and a `rhythm` takes over from its `line`.

## Level

Velocity runs 1 to 127 and 100 is a sound at its own level. A note's velocity is worked out in this order:

1. Its dynamic in a line. Otherwise the `velocity` setting, or the next number of a `velocity` list. A list starts again each bar, and one with bar lines gives each bar its own numbers. Otherwise 100.
2. × 1.3 for `X`, 0.45 for `o`, 1.25 for `!` in a line.
3. × `1 + pulse × lean`. Lean is 1 on the first beat, 0.5 on the middle beat of a bar with an even number of beats (4 or more), 0 on the other beats and −0.5 between beats.
4. `humanize`.
5. Kept within 1 to 127.

**Dynamics.** `ppp` is 26, `pp` 36, `p` 50, `mp` 64, `mf` 80, `f` 100, `ff` 118 and `fff` 127.

**Hairpins.** From `<` or `>` to the next dynamic the level moves note by note: note `j` of `n` is at `from + (to − from) × j/(n + 1)`, rounded. With no dynamic after it the hairpin moves 18. With none before it, it starts at 80. Rests don't count as notes.

`sfz` is one note at 118, and the level before it goes on. `fp` strikes one note at 100 and falls to half of that in 0.15 s, and 50 stands after it.

**Moving values.** `ramp` runs across its block, or the section when it is in the stem's body, and is read where a note starts. Hz values move by ratio (`a × (b/a)^p`), everything else in a straight line. `sweep` counts from the top of the song: sine is `(1 − cos 2πp)/2`, so it starts at the first value. `steps` with no `every` shares the block evenly. With `curve: late` a ramp is at `p^2.5`, where `p` runs 0 to 1 across the block, and with `curve: early` at `1 - (1 - p)^2.5`.

## Length

- A hit lasts its step, and each `-` adds one. A digit splits its step evenly.
- `length 50%` multiplies what is written.
- In a line `'` is 0.5 and `_` is 1, whatever `length` says.
- A way of playing, as a word in a line or as `technique`, multiplies too: `staccato` 0.45, `spiccato` 0.3, `marcato` 0.85, `tenuto` and `portato` 1. `'` and `_` win over it.
- A note joined to the next by a slur or `legato` runs on into it for a quarter of its own length, no less than 30 ms and no more than 80 ms, or for `overlap` when the stem sets it. The next note starts with no new attack. This needs a next note that starts where this one ends. A note that `length` or a mark has shortened is not joined.
- `~` to the same pitch makes one longer note. `~` after an entry in a pitch row makes the next note glide from it, over 60 ms, or over `glide`.
- `pedal chord` holds notes until the chord changes, and `pedal bar` until the bar line.

## Ornaments

A flam is a second stroke 28 ms before the hit, at half its level.

One ornament stroke is 85 ms, or less where the note is short. The neighbours are the next notes of the key above and below, or a whole tone with no key.

| mark | plays |
|---|---|
| `:trill` | The note and its upper neighbour in turn, `max(2, round(seconds / 0.085))` strokes, made odd so it ends on the note. The first is at full level, the rest at 0.88, each running 15 ms into the next |
| `:roll` | The note again and again, as many strokes as a trill before it is made odd. After the first they go 0.9, 0.97, 0.9 … |
| `:mordent` | Note, upper, then the note for the rest. Each of the first two lasts 85 ms, or a third of the note when that is less |
| `:turn` | Upper, note, lower, then the note for the rest. Each of the first three lasts 85 ms, or a quarter of the note |
| `:slide` | Glides into the next note over 0.35 of this one's length, between 50 and 250 ms |
| `:bend` | Scoops up from a semitone below |
| `:fall` | Drops away at the end |

A grace note lasts 55 ms, just before the beat, at 0.8 of the level. Several before one note follow each other, 55 ms each, and the last ends on the beat.

## Chance

Every draw is a pure function of the song's seed, a stream and a time, so it is the same on every pass and after every seek.

```js
// all 32-bit integer arithmetic; imul is a wrapping multiply
scramble(h)  = h = imul(h ^ (h >>> 16), 0x21f0aaad)
               h = imul(h ^ (h >>> 15), 0x735a2d97)
               return (h ^ (h >>> 15)) as unsigned

stream(text) = h = 2166136261
               for each UTF-16 unit c of text: h = imul(h ^ c, 16777619)
               return scramble(h ^ 0x27d4eb2f) as signed

draw(seed, stream, time)
             = t = round(time × 1e9) / 1e9, as a 64-bit float; lo and hi are its two 32-bit halves
               h = scramble(seed ^ 0x9e3779b9)
               h = scramble(h ^ lo)
               h = scramble(h ^ hi)
               h = scramble(h ^ imul(stream, 0x85ebca6b))
               return h / 2^32
```

`time` is in bars from the top of the song, before swing. A song with no `seed` line has seed 0.

The stream's text is `<stem> <use> <slot>`. The slot is the lane's name (`hat`), `rhythm`, `line0` for a stem's first line, `line1` for its second, and `score0` for a score row.

| use | text | what it does |
|---|---|---|
| `chance 70%` | `bass chance rhythm` | The hit is dropped when the draw is 0.7 or more |
| `humanize 8` | `bass humanize rhythm` | Adds `(draw − 0.5) × 2 × 8` to the velocity |
| `loose 10ms` | `bass loose rhythm` and `bass loose more rhythm` | Moves the note by `(draw + draw − 1) × 10ms` |

Each stroke of a roll or a ratchet draws for itself. The notes of a chord share one draw. Seeds are whole numbers, read as 32 bits. Songcode Studio can also play a song on a seed saved with the song and not written in it, so a `seed` line is the way to get the same draws everywhere.

## Pitch

`c4` is 60. Octaves go from c to b.

- `degrees` count from the tonic in `octave` (3 when the stem doesn't say). `8` in a seven-note scale is the octave. `b` and `#` move it a semitone.
- `octave` on a stem of `notes` or a `line` changes nothing. In a block it moves them by the difference from the stem's own `octave`.
- `tones` numbers count the chord's notes from the root upwards, extensions in their place (`9` is 14 semitones), and go on into the next octave. A slash bass changes `root` and the bottom of `all`, and not what the numbers count from.
- The chart is read where the hit is written, before swing. `anticipate 1/8` reads it an 8th later: on the next bar's chord, the next section's first chord, or the loop's first. At the end of a song that doesn't loop it reads nothing ahead.
- `transpose` comes last, after scale and chord.

Scales, in semitones from the tonic:

| scale | steps |
|---|---|
| `major` | 0 2 4 5 7 9 11 |
| `minor` | 0 2 3 5 7 8 10 |
| `dorian` | 0 2 3 5 7 9 10 |
| `phrygian` | 0 1 3 5 7 8 10 |
| `lydian` | 0 2 4 6 7 9 11 |
| `mixolydian` | 0 2 4 5 7 9 10 |
| `locrian` | 0 1 3 5 6 8 10 |
| `harmonic minor` | 0 2 3 5 7 8 11 |
| `melodic minor` | 0 2 3 5 7 9 11 |
| `major pentatonic` | 0 2 4 7 9 |
| `minor pentatonic` | 0 3 5 7 10 |
| `blues` | 0 3 5 6 7 10 |
| `whole tone` | 0 2 4 6 8 10 |
| `chromatic` | 0 1 2 3 4 5 6 7 8 9 10 11 |
| `harmonic major` | 0 2 4 5 7 8 11 |
| `major blues` | 0 2 3 4 7 9 |
| `diminished` | 0 2 3 5 6 8 9 11 |
| `half whole diminished` | 0 1 3 4 6 7 9 10 |
| `altered` | 0 1 3 4 6 8 10 |
| `lydian dominant` | 0 2 4 6 7 9 10 |
| `bebop` | 0 2 4 5 7 9 10 11 |
| `phrygian dominant` | 0 1 4 5 7 8 10 |
| `double harmonic major` | 0 1 4 5 7 8 11 |
| `hungarian minor` | 0 2 3 6 7 8 11 |
| `neapolitan minor` | 0 1 3 5 7 8 11 |
| `persian` | 0 1 4 5 6 8 11 |
| `hirajoshi` | 0 2 3 7 8 |
| `in sen` | 0 1 5 7 10 |
| `iwato` | 0 1 5 6 10 |
| `kumoi` | 0 2 3 7 9 |
| `pelog` | 0 1 3 7 8 |
| `egyptian` | 0 2 5 7 10 |
| `prometheus` | 0 2 4 6 9 10 |
| `augmented` | 0 3 4 7 8 11 |
| `enigmatic` | 0 1 4 6 8 10 11 |

Chords are a root, a quality and an optional slash bass. The common qualities, in semitones from the root:

| chord | steps |
|---|---|
| `C` | 0 4 7 |
| `Cm` | 0 3 7 |
| `C7` | 0 4 7 10 |
| `Cmaj7` | 0 4 7 11 |
| `Cm7` | 0 3 7 10 |
| `Cmmaj7` | 0 3 7 11 |
| `C6` | 0 4 7 9 |
| `Cm6` | 0 3 7 9 |
| `C69` | 0 4 7 9 14 |
| `C9` | 0 4 7 10 14 |
| `Cmaj9` | 0 4 7 11 14 |
| `Cm9` | 0 3 7 10 14 |
| `C11` | 0 4 7 10 14 17 |
| `Cm11` | 0 3 7 10 14 17 |
| `C13` | 0 4 7 10 14 21 |
| `Cmaj13` | 0 4 7 11 14 21 |
| `Cm13` | 0 3 7 10 14 17 21 |
| `Csus2` | 0 7 14 |
| `Csus4` | 0 7 17 |
| `C7sus4` | 0 7 10 17 |
| `C9sus4` | 0 7 10 14 17 |
| `Cadd9` | 0 4 7 14 |
| `Cmadd9` | 0 3 7 14 |
| `Cdim` | 0 3 6 |
| `Cdim7` | 0 3 6 9 |
| `Cm7b5` | 0 3 6 10 |
| `Caug` | 0 4 8 |
| `C7#5` | 0 4 8 10 |
| `C7b5` | 0 4 6 10 |
| `C7b9` | 0 4 7 10 13 |
| `C7#9` | 0 4 7 10 15 |
| `C7#11` | 0 4 7 10 18 |
| `Cmaj7#11` | 0 4 7 11 18 |
| `C7b13` | 0 4 7 10 20 |
| `C7alt` | 0 4 6 10 13 20 |
| `C5` | 0 7 |

## Voicings

`tones [all]` plays the chord as a keyboard player would hold it. [`conformance/voicings.json`](../conformance/voicings.json) has 14 chords in each voicing.

**close**, the default:

1. The anchor is the c two octaves above the stem's octave: `12 × (octave + 2)`.
2. Put the chord's tones in this order: third, seventh, sixth, 13th, 9th, 11th, fifth, root. Leave the root out when the chord has four tones or more. Keep the first four.
3. Put each at its highest place at or under the anchor.
4. With fewer than four voices, go on down: add the next of the tones kept in step 2 under the lowest voice until there are four. A root left out there stays out here.
5. Put the root, or the slash bass, at its highest place under all of them.

The others start from that:

| voicing | does |
|---|---|
| `rootless` | Leaves the bass off |
| `open` | The second voice from the top goes down an octave |
| `wide` | The bass goes down an octave and the top voice up one |
| `shell` | The bass, then the third and the seventh, counted up from the root in the stem's octave, and an octave higher when that is not above the bass. With no seventh it takes the sixth, and with no sixth the fifth. A chord with no third leaves it out |
| `smooth` | The inversion of the upper voices that moves least from the chord before |
| `guitar` | A shape a hand can hold in standard tuning |

**smooth.** For the first chord of a section, the same as close. After that, try each inversion of the upper voices, from all of them an octave down to all of them an octave up. Its cost is the sum, over its notes, of the distance to the nearest note of the chord before, plus the distance between the two chords' average pitches. Take the cheapest, and the first of two that tie, counting from the lowest. The bass stays where close puts it, or goes an octave down when it would not be under the rest. Two voices that land on one pitch sound once, and still count as two for the next chord.

**guitar.** Strings are 40 45 50 55 59 64. The first finger sits on fret 0 to 8, and the hand reaches 3 frets further. The lowest string that sounds is the sixth, fifth or fourth. It plays the bass, every string above it plays a chord tone, and each string is higher than the one before. Open strings are allowed in any position. Count a finger for each fretted string, and one finger for all the strings on the lowest fret when there are two or more. A shape is out when it takes more than four fingers, or when it is barred with four fingers and has an open string. Of the rest, take the one with the lowest cost:

| cost | for |
|---|---|
| 1.1 × | the first finger's fret |
| 0.35 × | fingers |
| 0.8 | a barre |
| 1.5 | a missing fifth |
| 8 | each other chord tone missing |
| 0.8 × | each third after the first |
| 0.9 × | each string that doesn't sound |

Of two that tie, the one found first wins, looking from fret 0 up, then with the sixth, the fifth and the fourth string lowest, then fret by fret with the open string last.

`octave` has no say in a guitar voicing. Single `tones` under `voicing guitar` go up by octaves until they are at 40 or higher.

## Strum

`strum 20ms` spaces a chord's notes 20 ms apart, low to high. `direction: up` is high to low, and `alternate` turns round on every second hit of the bar. `to: beat` starts early, so the last string is on the beat.

`direction: hand` goes down on the beat and up between. In a bar with 16ths in it, it goes down on the 8ths and up between those. In 6/8, 9/8 and 12/8 the 8ths go down, up, down. On the way up it plays the top three notes at 0.82 of the level. In each stroke the first string is at 0.86, rising evenly to 1 at the last.

## Harmony

`harmony chords` has a singer sing three copies of itself under the line: the chord's tones 3 to 17 semitones below the note, nearest first, with no tone twice and not the note's own tone, until there are three. `harmony prism` adds the line an octave down and the chord's root at least 5 semitones under the lowest copy. With no chord it takes the third and fifth below in the key, and the octave. The copies move when the chord changes under a held note.

## Form and mix

- `form` with one section is a loop. With more it is a song that ends.
- A name used twice in `form` is the same section. `verse 2` means its second time, and only then.
- A number in an arrange row plays the last that many bars of the section.
- Ducking with no detail drops 70% and comes back in 0.12 s.
- A stem's level is its row plus the rows of its groups, in dB. A level in a mix block replaces the row's own while the block lasts.
- The sound settings (filters, drive, reverb and so on) say what a player asked for. How they sound is each engine's own.
