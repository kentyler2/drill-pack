# drill-pack

A music-skill plugin for **drill**: one style family with four sub-styles, a writing vocabulary of
seventeen entries, and **220 patterns converted from 215 free drill MIDI files** — 46 drum grooves,
44 808 bass lines, 75 melodies and 55 one-shots, from eleven packs by five publishers.

The style family is `drill`; the entries are `drill/classic`, `drill/dark`, `drill/aggressive` and
`drill/chill`.

## Install

The plugin is published at <https://github.com/kentyler2/drill-pack>. Install it from a published
commit, so the piece that uses it can pin the exact source it came from:

```
python "C:\Users\njagi\ecc\skills\music-production\scripts\studio.py" plugin add https://github.com/kentyler2/drill-pack@<40-hex commit id> --yes --config "C:\Users\njagi\.music-skill\config.json" --output "C:\Users\njagi\.music-skill\config.drill.json"
```

One line: paste it as a single command. (PowerShell and cmd have no backslash line
continuation.)

`plugin add` writes a new config file; copy it over the old one to enable the plugin:

```
Copy-Item "C:\Users\njagi\.music-skill\config.drill.json" "C:\Users\njagi\.music-skill\config.json" -Force
```

Check what is enabled:

```
python "C:\Users\njagi\ecc\skills\music-production\scripts\studio.py" plugin list --config "C:\Users\njagi\.music-skill\config.json"
```

## Use

Set the piece's style to one of the entries:

```python
song = Song(TITLE, bars=32, tempo=142.0, meter=(4, 4),
            style='drill-pack:drill/classic',
            config=Path.home() / '.music-skill/config.json')
```

and pin the plugin the piece was written against:

```python
song.pin('drill-pack', '0.1.2', '<manifest sha256>',
         source='https://github.com/kentyler2/drill-pack', commit='<40-hex commit id>')
```

The writing vocabulary, read from the installed plugin:

```
python "C:\Users\njagi\ecc\skills\music-production\scripts\studio.py" vocabulary --style drill-pack:drill --config "C:\Users\njagi\.music-skill\config.json"
```

The guide, which is the long version of this readme, is installed with the plugin and is read at
`guides/drill.md`.

## What the pattern files hold

```
patterns/
  drums/*.json      46 files  one bar or more of a groove, as a step-sequencer grid and as notes
  bass/*.json       44 files  808 bass lines, as offsets from the pattern's own root
  melody/*.json     75 files  melodies and chord sets, as offsets from the pattern's own root
  oneshots.json     55 one-shots in one file
  sources.json      the eleven packs: publisher, title, url, terms, files converted
  manifest.json     every source file that was read, its SHA-256, and the pattern it became
```

**Drums.** Each file carries a `grid` — a list of bars, each a map of voice to a line of sixteen
characters (`x` a hit, `o` a probable hit, `.` a rest) — and a `notes` list with the bar, the beat,
the duration, the voice and the velocity of every hit.

**Bass and melody.** Each file carries a `root_pc` (the pattern's own root as a pitch class),
`notes` with `semitones` (the interval from that root), `octave`, `degree` and `velocity`, and a
`top_line` for the melody files that carry chords. To sound a pattern in a piece's key:

```
midi = 36 + piece_root_pc + 12 * octave + semitones
```

A pattern whose `root_inferred` is `true` was read from a pitch histogram rather than a file name —
check its root before building on it. `tempo_bpm` is `null` where the source file declared no tempo.

## Writing a groove with `blocks.drums`

The step sequencer takes **one bar** at a time:

```python
blocks.drums(bars=1, meter=[4, 4], seed=seed, feel='hiphop',
             complexity=0.5, intensity=0.5, fills=0,
             pattern={'closed_hat': 'x..x..x.x..x..x.',
                      'kick': 'x.........x.....',
                      'snare': '.......xx.......'})
```

`pattern` is `{voice: one bar}`, a voice of `blocks.PATTERN_VOICES` and a bar of sixteen characters.
`backbeat`, `kick`, `pulse` and `cymbal` must be left out when a pattern is given.

The voices it accepts are `kick`, `snare`, `clap`, `rim`, `closed_hat`, `pedal_hat`, `open_hat`,
`ride`, `crash`, `tom_high`, `tom_mid` and `tom_low`. This pack's `shaker`, `counter_hat`,
`counter_snare` and `perc` layers are **not** among them: they are written note by note (`shaker` is
MIDI pitch 70), or mapped onto `closed_hat` or `snare` by ear.

A multi-bar pattern is one call per bar, each block's notes offset to its own bar.

## Rights

The pattern data is converted from free packs by five publishers; the packs, their terms as they
were read, and what is and is not in this repository are set out in `NOTICE.md`. The source MIDI
files are **not** in this repository — each is named with its SHA-256 in `patterns/manifest.json`.
The plugin's own code and prose are MIT licensed: see `LICENSE`.
