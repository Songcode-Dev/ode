# Grammar

The shape of a song, for anyone writing a reader. [The language](language.md) and [rows and settings](rows-and-settings.md) say what each part means, and [how a song plays](playback.md) says what it sounds.

Text is UTF-8. `\r` is ignored. In the grammar, `{ }` means any number of times, `[ ]` means optional, and quoted text is written as it is.

## Words and values

```ebnf
comment     = "//", to the end of the line ;
end         = newline | ";" | end of text | before "}" ;
string      = '"', { any character but '"' and newline }, '"' ;
name        = a-z, { a-z | 0-9 | "_" } ;
digits      = 0-9, { 0-9 } ;
number      = digits, [ ".", digits ] ;
quantity    = [ "+" | "-" ], number, unit ;                (* no space before the unit *)
unit        = "hz" | "khz" | "ms" | "s" | "%" | "db" | "st" | "cents" | "oct" | "bits" | "bar" | "bars" ;
notevalue   = digits, "/", digits, [ "." ] ;
pan         = "C" | number, ( "L" | "R" ) ;
value       = quantity | [ "-" ], number | notevalue | pan | word ;
detail      = ",", word, ":", value ;
move        = ( "ramp" | "sweep" ), "(", value, ",", value, { detail }, ")"
            | "steps", "(", value, ",", value, { ",", value }, { detail }, ")" ;
row of X    = "[", { X }, { "|", { X } }, [ "|" ], "]" ;   (* a bar between each "|" *)
```

## A song

```ebnf
song        = "ode", [ version ], end, { statement } ;
version     = "1" | digits, ".", digits, [ ".", digits ] ;
statement   = title | tempo | meter | key | tuning | swing | feel | loose | seed | adventure | allow
            | form | chords | let | phrase | group | section | arrange | stem | score | mix ;

title       = "title", string ;
tempo       = "tempo", number ;
meter       = "meter", digits, "/", ( "2" | "4" | "8" | "16" ), [ ",", "beats:", digits, { "+", digits } ] ;
key         = "key", tonic, scale ;
tonic       = letter a-g, [ "#" | "b" ] ;
tuning      = "tuning", tonic, cents, { ",", tonic, cents } ;
swing       = "swing", percent, [ "8ths" | "16ths" ] ;
feel        = "feel", "[", ms, { ms }, "]" ;               (* 2, 3, 4, 6 or 8 times *)
loose       = "loose", ms ;
seed        = "seed", digits ;
adventure   = "adventure", percent ;
allow       = "allow", rule, { ",", rule } ;
rule        = "range" | "reach" | "hands" | "breath" | "speed" | "all" ;
form        = "form", name, digits, { ",", name, digits } ;
chords      = "chords", row of ( chord | "-" | "%" ) ;
let         = "let", name, "=", kind, row ;                (* kind is the word that row goes after in a stem *)
phrase      = "phrase", name, "{", body, "}" ;
group       = "group", name, ":", name, { ",", name } ;
section     = "in", sections, "{", { chords | key }, "}" ;
sections    = name, [ digits ], { ",", name, [ digits ] } ;
stem        = "stem", name, ":", sound, "{", body, "}" ;
sound       = name, [ ".", code ] ;
score       = "score", name, [ "bars", digits, "..", digits ], "{", { name, line row }, "}" ;
arrange     = "arrange", "{", "sections", "[", { name }, "]",
              { name, "[", { "x" | "." | digits }, "]" }, "}" ;   (* one mark for each section of the form *)
```

## Inside a stem

```ebnf
body        = { grid | pitches | line | from | setting | "play", name | allow | lyrics | stem block } ;
grid        = ( lane | "rhythm" ), ( row of step | name | "[", { step }, "]", "cycle", notevalue ) ;
pitches     = ( "notes" | "degrees" | "tones" ), ( row of entry | name ) ;
line        = "line", ( line row | name ) ;
from        = "from", row of time ;                        (* recordings only *)
setting     = word, [ value | list | move ], { detail } ;
list        = row of number ;                              (* velocity and take *)
lyrics      = "lyrics", [ bars ], "{", { string, end }, "}" ;
stem block  = ( "in", sections
              | "last", bars, "into", sections
              | ( "bar" | "bars" ), digits, [ "..", digits ], "of", digits ), "{", body, "}" ;
```

`gate` is the one setting whose value is a row of steps.

## Inside a row

```ebnf
step        = "x" | "X" | "o" | "f" | "." | "-" | "2" … "8" | "%" ;
note        = letter a-g, [ "#" | "b" ], [ "-" ], octave ;
degree      = [ "b" | "#" ], digits, { "'" | "," } ;
tone        = ( "root" | "all" | 1-9 ), { "'" | "," } ;
entry       = pitch, { "+", pitch }, [ "~" ] ;             (* pitch is a note, a degree or a tone *)

line row    = "[", line bar, { "|", line bar }, [ "|" ], "]" ;
line bar    = [ digits, ":" ], { line note | grace | dynamic | "<" | ">" | playing | quote } ;
line note   = ( "r" | note, { "+", note } ), [ "/", length, { "." } ], { "~" | "'" | "_" | "!" }, [ ":", ornament ] ;
grace       = note, { "+", note }, "/g" ;
slur        = "(" against the first note, ")" against the last ;
dynamic     = "ppp" | "pp" | "p" | "mp" | "mf" | "f" | "ff" | "fff" | "sfz" | "fp" ;
ornament    = "trill" | "mordent" | "turn" | "roll" | "bend" | "fall" | "slide" ;
playing     = a way or a style of playing, such as "pizz" or "stacc" ;
quote       = name, [ "(", change, { ",", change }, ")" ] ;
change      = ( "up" | "down" ), ( digits | quantity )
            | ( "first" | "last" ), ( digits | bars )
            | "inverted" | "reversed" | "slower" | "faster" ;
```

## The mix

```ebnf
mix         = "mix", "{", { mix row | duck | reverb | master | mix block }, "}" ;
mix row     = name, level, { ",", mix part } ;             (* the level comes first, in db *)
mix part    = "mute" | "pan:", pan | "wide:", percent ;
duck        = "duck", name, { ",", name }, "under", name, { detail } ;
reverb      = "reverb", word, ":", value, { detail } ;     (* decay, tone, early *)
master      = "master", word, ":", value, { detail } ;     (* ceiling, finish, drive, touch *)
mix block   = ( as a stem block opens ), "{", { block row }, "}" ;
block row   = name, block part, { ",", block part }        (* name is a stem, a group or "master" *)
            | name, effect, [ value | move | row of step ], { detail } ;
block part  = level | move | "pan:", ( pan | move ) | "fade in" | "fade out" | "mute" ;
```

## Rules the grammar can't show

- A statement ends at a newline or `;`. A newline inside `[ ]` or `( )` doesn't end it.
- Spaces inside a step row group the marks and are otherwise ignored. Groups have to be the same size, unless they follow the meter's `beats`.
- Lengths in a line are 1, 2, 4, 8, 16, 32, 64 and the triplets 3, 6, 12, 24, 48. One dot is ×3/2, two are ×7/4.
- `let` of kind `line` names a theme. The name can't be one that reads as a note, a rest or a dynamic.
- A stem can't be called `sections`, `duck`, `reverb` or `master`.
- Every number has [limits](rows-and-settings.md#limits), and every count has to add up.

## Reading strictly

Songcode plays through small mistakes: it pads a short bar with silence, leaves out a word it can't read, and reports each one as an error. Every one of those is still an error in the song. A reader that refuses the song on the first error is reading Ode correctly, and no song that Songcode reports clean depends on the forgiving.

## Versions

- The first line that isn't blank or a comment is `ode`, `ode X.Y` or `ode X.Y.Z`. Anything else isn't Ode.
- A bare `ode` means the newest Ode the reader knows.
- `ode 1` is the line from before versions and means 0.3.0.
- A song that names a version asks for that version or newer. A reader refuses a version newer than it knows and says both numbers.
- Every version so far reads all the songs of the versions before it.
