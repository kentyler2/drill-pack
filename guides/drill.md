# drill-pack: drill

A plugin adding drill as a style family: the main sound and three variants (classic, dark,
aggressive, chill), a writing vocabulary for its rhythms, textures and harmony, and 220 patterns
converted from eleven free drill MIDI packs — 46 drum grooves, 44 808 bass lines, 75
melodies and 55 one-shots. Every entry that rests on a source cites it; the rest are marked as
the author's choices.

The source MIDI files themselves are not in this repository. What ships is the converted data:
each pattern records where it came from and the SHA-256 of the file it was read from
(`patterns/manifest.json`), and the packs are named in `NOTICE.md`.

## The sound

Drill grew out of Chicago drill and took a faster, colder shape in South London. Wikipedia's
"UK drill" puts the essentials in one sentence: "the hi-hats have moved from on-beat and triplet
subdivisions to a steady 3+3+2 polyrhythm, hi-hat pattern, with snares landing on the fourth
beat instead of the third every 2 bars. Instrumentals often also have a sliding bass, hard
hitting kicks, and dark melodies."

So: a half-time feel at full speed. The hats run a 3+3+2 pattern over the sixteenths (a sped-up
tresillo), the snare lands on beat four every other bar, the kick is hard and sparse, the 808
slides between notes instead of landing cleanly, and the melody is dark and sits low.

## Tempo and form

138–151 BPM is the style's range. The drum grooves here are 140 or 142; the 808s and melodies
run 90–155, and each file names its tempo. The feel is half-time even though the tempo is not:
two bars of 4/4 read as one long bar.

The form is a groove, not a song form. Two- and four-bar cycles, and changes made by adding and
removing layers: drums alone, then the 808, then the melody, then the crash. For a two- to
four-minute piece, one harmonic cycle and four or five sections is enough.

## The parts

| part | job |
|---|---|
| 808 bass | the low end and the harmony at once: a pedal root that slides to a borrowed note and back |
| kick | hard and sparse; the weight under the snare rather than a pulse on every beat |
| snare | on beat four every second bar; the half-time anchor |
| hats | the 3+3+2 sixteenth pattern; the engine of the groove |
| shaker | an extra layer of sixteenths, written by hand (it is not a step-sequencer voice) |
| melody | dark, low and short: a two- or four-bar figure, not a tune |
| pads or chords | behind, on the borrowed chord, filling the space the melody leaves |
| crash | once, at the hook |

## The groove

Half-time. The hats are the clock; the kick answers them; the snare arrives on beat four every
other bar. Keep the cycle short (two bars, four bars) and let it repeat — in drill the loop is
the point, and a part that repeats its two- or four-bar pattern is the style's normal state.

The 808 slides: notes overlap, the second note starts before the first has ended, and the slide
is the effect. A bass line that lands cleanly on every note sounds like a pop bass, not a drill
808. Write the overlapping notes with their real durations and let the portamento do the rest.

## Harmony

Minor, and borrowed. The packs' own 808 files are named for the chords they use: `i-bII`
(C minor with a C# in the bass) and `i-bVI-V` (C minor, A♭ major, G). The bass carries the
borrowed chord, so a note outside the written triad is usually the harmony and not a mistake.

Keep the cycle short — two bars of i-bVI-V is enough — and let the melody sit inside it rather
than over a new chord every bar.

## Mix

The 808 is centred and heavy, with the slides audible; the kick is dry and hits hard; the hats
are wide and quiet behind the snare; the melody is dark and forward; pads sit well back. Give the
808 room and do not crush the master: the low end is the whole record.

## classic

The main sound: half-time drums with 3+3+2 hats, a snare on beat four every second bar, a
sliding 808, a dark low melody and pads behind. 138–151 BPM. This is the entry to start from
unless the piece is explicitly darker or busier.

## dark

Darker and a little slower: 138–145 BPM, where the packs' own 140–142 BPM patterns sit. The
melody stays in the low register and darker still (BVKER's "Dark Drill" figures and @spat's dark
keys are the material), the pads open up a fifth, and the crash is saved for the end.

## aggressive

The busy end: 140–151 BPM, where The Sonic Secrets' `Drill_10_Busy_hats_142bpm.mid` and BVKER's
`18_Aggressive_Drill_Strings_Melody_140BPM_E_Phrygian.mid` sit. More hats, a second snare layer
(counter-snare), faster kick patterns and the loudest melody in the pack: an octave up, doubled,
with a crash on the hook.

## chill

The slower, softer end: 135–145 BPM, where BVKER's `30_Chill_Drill_Piano_Melody_140BPM_Amin.mid`
sits. Half the hats, a pad instead of a melody for most of the piece, the 808 softer and the
snare pushed back. The groove is the same; the edge is off it.

## Writing it in this skill

- Every pitch, duration and velocity is written into `song.json` by a `compose.py` on
  `musiclib.builder`. The plugin supplies the material; the script supplies the notes.
- `blocks.drums(bars=1, meter=[4, 4], seed=seed, feel='hiphop', complexity=0.5, intensity=0.5,
  fills=0, pattern={voice: bar})` writes one bar of a groove on the step sequencer's grid:
  `{voice: one bar}`, a voice of `blocks.PATTERN_VOICES` and a bar of sixteen characters (`x` a
  hit, `o` a probable hit, `.` a rest). `backbeat`, `kick`, `pulse` and `cymbal` must be left
  out when a pattern is given — the block raises `ValueError` if they are not.
- The voices that block accepts are `kick`, `snare`, `clap`, `rim`, `closed_hat`, `pedal_hat`,
  `open_hat`, `ride`, `crash`, `tom_high`, `tom_mid` and `tom_low`.
- This pack's `shaker`, `counter_hat`, `counter_snare` and `perc` layers are **not** among them.
  They are written note by note (`shaker` is MIDI pitch 70), or mapped onto `closed_hat` or
  `snare` by ear. The `shaker` and `counter_hat` files are single-voice layers: their `notes`
  carry the bar, the beat, the duration and the velocity, and they drop straight into a part.
- A drum pattern's `grid` is the step-sequencer form: a list of bars, each a map of voice to a
  line of sixteen characters. Feed one bar at a time; `blocks.drums` writes the same bar for
  every bar of the block, so a multi-bar pattern is one call per bar, each block's notes offset
  to its bar (a block's notes are in beats from the block's own first bar).
- A drum pattern's `notes` are the full velocity-bearing form (bar, beat, duration, voice,
  velocity), for writing a layer by hand.
- A bass or melody pattern's `notes` carry `semitones` — the interval from that pattern's own
  `root_pc` — with `octave`, `degree` and `velocity`. To sound it in the piece's key, add the
  piece's root pitch class: `midi = 36 + piece_root_pc + 12 * octave + semitones`. The pattern's
  own `octave` is kept, so a pattern's register survives the transposition.
- `degree` reads the interval against the natural minor scale (`1`, `b2`, `2`, `b3`, `3`, `4`,
  `b5`, `5`, `b6`, `6`, `b7`, `7`).
- A pattern whose `root_inferred` is `true` was read from a pitch histogram rather than a file
  name: check its root before building on it.
- A Sonic Secrets bass pattern's `companion_drums` names the drum pattern that ships in the same
  file.
- `tempo_bpm` is `null` where the source file declared no tempo (nine of the BVKER melodies):
  read the tempo from the file name.
- Every pattern file carries `style: "drill/classic"`, because the source files do not name a
  variant. Which of the four sub-styles a pattern suits is the writer's judgement.
## Drum patterns

| pattern file | pack | bars | BPM | what it is |
|---|---|---|---|---|
| `clap-01-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the clap layer on its own, 4 hits |
| `clap-02-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the clap layer on its own, 16 hits |
| `clark-audio-drill-hihat-midi-01` | Drill HiHat MIDI | 4 | 140 | the closed hat layer on its own, 24 hits |
| `clark-audio-drill-hihat-midi-02` | Drill HiHat MIDI | 4 | 140 | the closed hat layer on its own, 30 hits |
| `clark-audio-drill-hihat-midi-03` | Drill HiHat MIDI | 4 | 140 | the closed hat layer on its own, 27 hits |
| `clark-audio-drill-hihat-midi-04` | Drill HiHat MIDI | 4 | 140 | the closed hat layer on its own, 28 hits |
| `clark-audio-drill-hihat-midi-05` | Drill HiHat MIDI | 4 | 140 | the closed hat layer on its own, 32 hits |
| `closed-hat-01-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the closed hat layer on its own, 45 hits |
| `closed-hat-01-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the closed hat layer on its own, 56 hits |
| `closed-hat-02-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the closed hat layer on its own, 44 hits |
| `closed-hat-02-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the closed hat layer on its own, 56 hits |
| `closed-hat-03-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the closed hat layer on its own, 49 hits |
| `counter-hat-01-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the counter hat layer on its own, 47 hits |
| `counter-hat-01-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the counter hat layer on its own, 28 hits |
| `counter-hat-02-140` | Free Drill Drums MIDI Pack 01 | 7 | 140 | the counter hat layer on its own, 28 hits |
| `counter-hat-02-142` | Free Drill Drums MIDI Pack 01 | 7 | 142 | the counter hat layer on its own, 24 hits |
| `counter-hat-03-140` | Free Drill Drums MIDI Pack 01 | 7 | 140 | the counter hat layer on its own, 18 hits |
| `counter-snare-03-140` | Free Drill Drums MIDI Pack 01 | 7 | 140 | the counter snare layer on its own, 9 hits |
| `drill-01-main-142bpm` | Drill Drum MIDI | 2 | 142 | closed_hat, kick, rim, snare — 24 hits |
| `drill-02-variation-140bpm` | Drill Drum MIDI | 2 | 140 | closed_hat, kick, open_hat, rim, snare — 26 hits |
| `drill-03-main-with-fill-142bpm` | Drill Drum MIDI | 4 | 142 | closed_hat, kick, rim, snare — 53 hits |
| `drill-04-variation-with-fill-140bpm` | Drill Drum MIDI | 4 | 140 | closed_hat, kick, open_hat, rim, snare — 58 hits |
| `drill-05-8bar-section-142bpm` | Drill Drum MIDI | 8 | 142 | closed_hat, crash, kick, open_hat, rim, snare — 112 hits |
| `drill-06-intro-142bpm` | Drill Drum MIDI | 2 | 142 | closed_hat, rim — 17 hits |
| `drill-07-stripped-142bpm` | Drill Drum MIDI | 2 | 142 | kick, snare — 7 hits |
| `drill-08-breakdown-142bpm` | Drill Drum MIDI | 2 | 142 | closed_hat, rim, snare — 21 hits |
| `drill-09-drop-142bpm` | Drill Drum MIDI | 2 | 142 | closed_hat, crash, kick, rim, snare — 25 hits |
| `drill-10-busy-hats-142bpm` | Drill Drum MIDI | 2 | 142 | closed_hat, kick, rim, snare — 48 hits |
| `kick-01-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the kick layer on its own, 16 hits |
| `kick-01-142` | Free Drill Drums MIDI Pack 01 | 7 | 142 | the kick layer on its own, 15 hits |
| `kick-02-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the kick layer on its own, 15 hits |
| `kick-02-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the kick layer on its own, 15 hits |
| `kick-03-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the kick layer on its own, 13 hits |
| `open-hat-02-140` | Free Drill Drums MIDI Pack 01 | 7 | 140 | the open hat layer on its own, 4 hits |
| `perc-02-142` | Free Drill Drums MIDI Pack 01 | 5 | 142 | the perc layer on its own, 6 hits |
| `shaker-01-140` | Free Drill Drums MIDI Pack 01 | 7 | 140 | the shaker layer on its own, 15 hits |
| `shaker-01-142` | Free Drill Drums MIDI Pack 01 | 5 | 142 | the shaker layer on its own, 8 hits |
| `snare-01-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the snare layer on its own, 8 hits |
| `snare-01-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the snare layer on its own, 8 hits |
| `snare-02-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the snare layer on its own, 8 hits |
| `snare-02-142` | Free Drill Drums MIDI Pack 01 | 8 | 142 | the snare layer on its own, 9 hits |
| `snare-03-140` | Free Drill Drums MIDI Pack 01 | 8 | 140 | the snare layer on its own, 8 hits |
| `sonic-808-drill-808-am-i-bii-v1-142bpm` | Drill 808 (slides) | 4 | 142 | closed_hat, kick, rim, snare — 48 hits |
| `sonic-808-drill-808-am-i-bvi-v-v1-142bpm` | Drill 808 (slides) | 4 | 142 | closed_hat, kick, rim, snare — 48 hits |
| `sonic-808-drill-808-cm-i-bii-v1-142bpm` | Drill 808 (slides) | 4 | 142 | closed_hat, kick, rim, snare — 48 hits |
| `sonic-808-drill-808-cm-i-bvi-v-v1-142bpm` | Drill 808 (slides) | 4 | 142 | closed_hat, kick, rim, snare — 48 hits |

## Bass patterns

| pattern file | pack | bars | BPM | key | what it is |
|---|---|---|---|---|---|
| `clark-audio-drill-808-midi-01-cm` | Drill 808 MIDIs | 4 | 140 | C minor | C minor: 1, 5, b6 — a sliding 808 |
| `clark-audio-drill-808-midi-02-cm` | Drill 808 MIDIs | 4 | 145 | C minor | C minor: 1, b6, 5 — a held 808 |
| `clark-audio-drill-808-midi-03-c` | Drill 808 MIDIs | 4 | 140 | C major | C major: 1, b2 — a held 808 |
| `clark-audio-drill-808-midi-04-e` | Drill 808 MIDIs | 8 | 145 | E major | E major: 1, 4 — a held 808 |
| `clark-audio-drill-808-midi-05-em` | Drill 808 MIDIs | 4 | 130 | E minor | E minor: 1, 5, b6 — a sliding 808 |
| `clark-audio-drill-808-midi-06-cm` | Drill 808 MIDIs | 4 | 144 | C minor | C minor: 1, 5, b6, 7, b3 — a held 808 |
| `clark-audio-drill-808-midi-07-dm` | Drill 808 MIDIs | 2 | 130 | D minor | D minor: b5, 2, b2, 7, 6 — a sliding 808 |
| `clark-audio-drill-808-midi-08-em` | Drill 808 MIDIs | 4 | 130 | E minor | E minor: b7, 1, 3, b5, 4 — a sliding 808 |
| `clark-audio-drill-808-midi-09-em` | Drill 808 MIDIs | 4 | 130 | E minor | E minor: b7, b5, 4, 1 — a sliding 808 |
| `clark-audio-drill-808-midi-10-em` | Drill 808 MIDIs | 4 | 130 | E minor | E minor: b5, 7, 2, b2 — a held 808 |
| `clark-audio-drill-808-midi-11-am` | Drill 808 MIDIs | 2 | 130 | A minor | A minor: 3, 7, b2 — a sliding 808 |
| `clark-audio-drill-808-midi-12-bm` | Drill 808 MIDIs | 8 | 130 | B minor | B minor: 6, 2, b2, b3, 1, 4, 3, 7 — a sliding 808 |
| `clark-audio-drill-808-midi-13-dm` | Drill 808 MIDIs | 4 | 130 | D minor | D minor: b5, b2, 6, b6 — a sliding 808 |
| `clark-audio-drill-808-midi-14-dm` | Drill 808 MIDIs | 4 | 130 | D minor | D minor: b5, 2, b2, 7, 6, b6 — a sliding 808 |
| `drill-808-am-i-bii-v1-142bpm` | Drill 808 (slides) | 4 | 142 | A minor | A minor: 1, b2, b6 — a sliding 808 (ships with its own drum pattern) |
| `drill-808-am-i-bvi-v-v1-142bpm` | Drill 808 (slides) | 4 | 142 | A minor | A minor: 1, 5, b6 — a sliding 808 (ships with its own drum pattern) |
| `drill-808-cm-i-bii-v1-142bpm` | Drill 808 (slides) | 4 | 142 | C minor | C minor: 1, b2, b6 — a sliding 808 (ships with its own drum pattern) |
| `drill-808-cm-i-bvi-v-v1-142bpm` | Drill 808 (slides) | 4 | 142 | C minor | C minor: 1, 5, b6 — a sliding 808 (ships with its own drum pattern) |
| `spat-808-midi-01` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 5, b6, b3, 2, 4 — a sliding 808 |
| `spat-808-midi-02` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 5, b6, 4, b3 — a sliding 808 |
| `spat-808-midi-03` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b2, 5, b6 — a sliding 808 |
| `spat-808-midi-04` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b2, b7, 5, b6 — a sliding 808 |
| `spat-808-midi-05` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b2, b7, 5, 4, b6 — a sliding 808 |
| `spat-808-midi-06` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b6, b7, 5, b2, b3, 4, 2 — a sliding 808 |
| `spat-808-midi-07` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 2, 5, b3, b6, 4 — a sliding 808 |
| `spat-808-midi-08` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b7, 5, b6 — a sliding 808 |
| `spat-808-midi-09` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b6, b3, 2, 5 — a sliding 808 |
| `spat-808-midi-10` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b6, 5, 4, b3, 2 — a sliding 808 |
| `spat-808-midi-11` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 5, b6, b2, b3, 2 — a sliding 808 |
| `spat-808-midi-12` | 808 MIDI pack | 8 | 144 | Eb minor | Eb minor: 6, 3, 1, 4, 7, b7 — a sliding 808 |
| `spat-808-midi-13` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b6, 5, b2, b7, b3, 2 — a sliding 808 |
| `spat-808-midi-14` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 5, b6, b3, 2, b2, 4 — a sliding 808 |
| `spat-808-midi-15` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b6, 5, b2, b7, b3, 2 — a sliding 808 |
| `spat-808-midi-16` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b3, 2, 5, b6 — a sliding 808 |
| `spat-808-midi-17` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 5, b6, b3, 2 — a sliding 808 |
| `spat-808-midi-18` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, 2, 5, b3 — a sliding 808 |
| `spat-808-midi-19` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b2, b3, b6, 5, 2 — a sliding 808 |
| `spat-808-midi-20` | 808 MIDI pack | 8 | 144 | C minor | C minor: 1, b3, 2, b2 — a held 808 |
| `spat-808-midi-21` | 808 MIDI pack | 8 | 143 | C minor | C minor: 1, 4, b2, 5, b7, b6 — a sliding 808 |
| `spat-808-midi-22` | 808 MIDI pack | 8 | 147 | C minor | C minor: 1, b7, 5, b6, 2 — a sliding 808 |
| `spat-808-midi-23` | 808 MIDI pack | 8 | 145 | C minor | C minor: 1, b6, 5, b3, 2 — a sliding 808 |
| `spat-808-midi-24` | 808 MIDI pack | 8 | 150 | C minor | C minor: 1, b2, b6, 5, b3, 2 — a sliding 808 |
| `spat-808-midi-25` | 808 MIDI pack | 8 | 143 | C minor | C minor: 1, 5, 3, b6, b2, b3 — a sliding 808 |
| `spat-808-midi-26` | 808 MIDI pack | 8 | 155 | C minor | C minor: 1, 5, b6, b2 — a sliding 808 |

## Melody patterns

| pattern file | pack | bars | BPM | key | what it is |
|---|---|---|---|---|---|
| `03-dark-drill-chords-140bpm-c-phrygian` | Drill Essentials (Demo) | 8 | — | C phrygian | 2 voices, chords with a top line: b6, 5, 4 |
| `03-dark-drill-melody-140bpm-c-phrygian` | Drill Essentials (Demo) | 8 | — | C phrygian | a single line: 4, 1, b2, b3 |
| `05-dramatic-drill-strings-melody-140bpm-dmin` | Drill Essentials (Demo) | 8 | — | D minor | 3 voices, chords with a top line: 1, 5, b3, b6, 2, b7 |
| `18-aggressive-drill-strings-melody-140bpm-e-phrygian` | Drill Essentials (Demo) | 8 | — | E phrygian | 2 voices, chords with a top line: 1, 5, 4, b6 |
| `20-vinyl-drill-pad-chords-140bpm-e-phrygian` | Drill Essentials (Demo) | 9 | — | E phrygian | 3 voices, chords with a top line: 4, 5 |
| `20-vinyl-drill-piano-melody-140bpm-e-phrygian` | Drill Essentials (Demo) | 7 | — | E phrygian | a single line: b6, 1, 4 |
| `21-dark-drill-guitar-melody-140bpm-emin` | Drill Essentials (Demo) | 8 | — | E minor | a single line: 5, 1, 4, b6 |
| `30-chill-drill-piano-melody-140bpm-amin` | Drill Essentials (Demo) | 8 | — | A minor | 4 voices, chords with a top line: 2, 1, b3, 5, b6 |
| `31-aggressive-drill-melody-140bpm-a` | Drill Essentials (Demo) | 8 | — | Bb major | 2 voices, chords with a top line: 1, 5, 2, b6, b2, b3 |
| `air-f-minor-midi-spat-kontakt-7-1` | Drill Melodies (MIDI) | 8 | 140 | F# minor | 3 voices, chords with a top line: 3, 2, 4, 6, 1, 7 (Kontakt 7 1) |
| `ancient-c-minor-spat-fl-keys-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | C minor | 2 voices, chords with a top line: 5, 1, 2, b3, 4 (FL Keys 1) |
| `batman-d-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | Eb minor | 2 voices, chords with a top line: 5, 1, b3, 2, b6 (FL Keys 1) |
| `batman-d-minor-midi-spat-fl-keys-3` | Drill Melodies (MIDI) | 8 | 140 | Eb minor | a single line: 5, 4, b6, 1, b3, 2 (FL Keys 3) |
| `blues-d-minor-spat-fl-keys-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | D minor | 4 voices, chords with a top line: 5, b6, 1, b7, 2, 4 (FL Keys 1) |
| `bullet-a-minor-spat-fl-keys-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | A minor | 4 voices, chords with a top line: 2, b3, 5, b6, 4 (FL Keys 1) |
| `cali-c-minor-midi-spat-kontakt-7-1` | Drill Melodies (MIDI) | 8 | 140 | C minor | 3 voices, chords with a top line: 1, 2, b6, b3, 5, 4 (Kontakt 7 1) |
| `chill-e-minor-spat-cymatics-grandmother-keys-one-shot-c-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 90 | E minor | 5 voices, chords with a top line: 1, b7, 5, b3, 4 (Cymatics - Grandmother Keys One Shot - C 1) |
| `crying-c-minor-spat-fl-keys-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | C minor | 3 voices, chords with a top line: 5, b3, 2, 1, b6 (FL Keys 1) |
| `dark-d-minor-spat-srx-studio-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 141 | Eb minor | 3 voices, chords with a top line: 5, b6, b3, 2, 1 (SRX STUDIO(VST2 64bit) 1) |
| `dent-g-minor-spat-kontakt-7-2-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 143 | G minor | 2 voices, chords with a top line: 1, 2, b3, 4, b6, 5 (Kontakt 7 #2 1) |
| `eagle-d-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | Eb minor | 6 voices, chords with a top line: 5, b6, 1, 2, 4, b3 (FL Keys 1) |
| `empty-g-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 8 | 150 | Ab minor | 2 voices, chords with a top line: 5, 1, b3, 4, 2, b6, b7, 7 (Xpand!2 1) |
| `fault-c-minor-spat-morphine-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 143 | C# minor | 3 voices, chords with a top line: 1, b3, 2, b6, 5 (Morphine 1) |
| `feeling-d-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | D minor | 3 voices, chords with a top line: 1, b3, 5, 2, b7 (FL Keys 1) |
| `gaza-e-minor-midi-spat-xpand-2-4-1` | Drill Melodies (MIDI) | 8 | 150 | E minor | 4 voices, chords with a top line: 5, b3, 4, 2 (Xpand!2 #4 1) |
| `glory-d-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | D minor | 4 voices, chords with a top line: 1, b6, 5, b3, 2, 4 (FL Keys 1) |
| `glory-d-minor-spat-kontakt-7-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 141 | Eb minor | 3 voices, chords with a top line: 5, b6, b3, 2, 1 (Kontakt 7 1) |
| `goal-f-minor-midi-spat-kontakt-7-1` | Drill Melodies (MIDI) | 8 | 120 | F minor | 4 voices, chords with a top line: 1, b3, 5, b7, 2, 4 (Kontakt 7 1) |
| `goal-ii-f-minor-midi-spat-kontakt-7-1` | Drill Melodies (MIDI) | 8 | 120 | F minor | 4 voices, chords with a top line: b3, 5, b7, 4 (Kontakt 7 1) |
| `horus-c-minor-spat-srx-strings-vst3-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 143 | C minor | 3 voices, chords with a top line: 2, 1, b3, 4, 5 (SRX STRINGS(VST3 64bit) 1) |
| `hunter-e-minor-midi-spat-xpand-2-3-1` | Drill Melodies (MIDI) | 8 | 152 | E minor | 5 voices, chords with a top line: 5, 4, 2, b3, 1 (Xpand!2 #3 1) |
| `imper-e-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 8 | 150 | E minor | 5 voices, chords with a top line: 5, 1, 2, b3 (Xpand!2 1) |
| `keep-c-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | C minor | 2 voices, chords with a top line: 1, 5, 2, b3, b6, 4 (FL Keys 1) |
| `lil-baby-c-minor-spat-srx-piano-2-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | C# minor | 5 voices, chords with a top line: 1, 2, b3, 4, 5, b6 (SRX PIANO 2(VST2 64bit) 1) |
| `lo-fi-e-minor-spat-srx-electric-piano-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 90 | E minor | 5 voices, chords with a top line: 7, 1, 3, 5, 6, 2, 4 (SRX ELECTRIC PIANO(VST2 64bit) 1) |
| `mad-d-minor-spat-xpand-2-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 141 | Eb minor | 3 voices, chords with a top line: b3, 2, 1, 4, 5, b6 (Xpand!2 1) |
| `mobile-e-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 8 | 152 | E minor | 5 voices, chords with a top line: 5, 4, b3, 2 (Xpand!2 1) |
| `mozart-c-minor-spat-srx-piano-2-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 142 | C# minor | 3 voices, chords with a top line: 5, 1, 2, b3, 4, b6, 7 (SRX PIANO 2(VST2 64bit) 1) |
| `need-you-c-minor-midi-spat-kontakt-7-1` | Drill Melodies (MIDI) | 8 | 140 | C minor | 5 voices, chords with a top line: 2, 1, b3 (Kontakt 7 1) |
| `old-f-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 4 | 140 | F minor | 5 voices, chords with a top line: 5, 2, b3, b6 (FL Keys 1) |
| `organ-c-minor-spat-morphine-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 143 | C minor | 2 voices, chords with a top line: b6, b2, 3, b3, b5, 6, 1 (Morphine 1) |
| `rush-d-minor-spat-xpand-2-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 142 | Eb minor | 6 voices, chords with a top line: 5, b6, 4 (Xpand!2 1) |
| `sad-d-minor-spat-srx-piano-2-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 152 | D minor | a single line: 5, 2, b3, 4, b6 (SRX PIANO 2(VST2 64bit) 1) |
| `silent-e-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 8 | 150 | E minor | 5 voices, chords with a top line: 5, 1, 2, b3 (Xpand!2 1) |
| `simple-e-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 4 | 140 | E minor | 4 voices, chords with a top line: 5, b3, 2, 4 (Xpand!2 1) |
| `soul-c-minor-spat-kontakt-7-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 143 | C minor | 3 voices, chords with a top line: 5, b6, b3, 2, 1, 4, 7 (Kontakt 7 1) |
| `spat-melo-midi-01-fl-keys-1` | Melos - melo midi | 8 | 140 | C minor | 3 voices, chords with a top line: b6, 5, 1, b7 (FL Keys 1) — root read from the pitches, not the file name |
| `spat-melo-midi-02-fl-keys-1` | Melos - melo midi | 8 | 140 | C minor | a single line: b3, 5, b7, 2, 1, 4, b6, 3, 7 (FL Keys 1) — root read from the pitches, not the file name |
| `spat-melo-midi-03-fl-keys-1` | Melos - melo midi | 8 | 140 | G minor | 5 voices, chords with a top line: 1, b3, b2, 4, 5, b6 (FL Keys 1) — root read from the pitches, not the file name |
| `spat-melo-midi-04-fl-keys-1` | Melos - melo midi | 8 | 140 | C minor | 4 voices, chords with a top line: 5, 1 (FL Keys 1) — root read from the pitches, not the file name |
| `spat-melo-midi-05-fl-keys-1` | Melos - melo midi | 8 | 140 | C minor | 4 voices, chords with a top line: b6, 5, b7, 4 (FL Keys 1) — root read from the pitches, not the file name |
| `spat-melo-midi-06-xpand-2-1` | Melos - melo midi | 8 | 135 | C minor | 3 voices, chords with a top line: 7, 1, b3, 5, b5, 3, 6 (Xpand!2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-07-xpand-2-1` | Melos - melo midi | 8 | 140 | C minor | 3 voices, chords with a top line: 1, 2, b3, 4, 5 (Xpand!2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-08-kontakt-7-1` | Melos - melo midi | 8 | 122 | C minor | 2 voices, chords with a top line: 5, b6 (Kontakt 7 1) — root read from the pitches, not the file name |
| `spat-melo-midi-09-kontakt-7-1` | Melos - melo midi | 8 | 122 | C minor | 3 voices, chords with a top line: 1, b6, 5, 4, b7 (Kontakt 7 1) — root read from the pitches, not the file name |
| `spat-melo-midi-10-xpand-2-1` | Melos - melo midi | 8 | 122 | C minor | a single line: b7, b6, 5, 1, 2, b3 (Xpand!2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-11-xpand-2-1` | Melos - melo midi | 16 | 130 | G minor | 2 voices, chords with a top line: 1, b6, 5, b2, 4 (Xpand!2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-12-kontakt-7-2-1` | Melos - melo midi | 16 | 130 | G minor | 3 voices, chords with a top line: 4, b2, 1 (Kontakt 7 #2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-13-xpand-2-1` | Melos - melo midi | 8 | 153 | C minor | 4 voices, chords with a top line: 5, 4, b3, 2, b6 (Xpand!2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-14-kontakt-7-1` | Melos - melo midi | 8 | 153 | C minor | 3 voices, chords with a top line: b2, 1 (Kontakt 7 1) — root read from the pitches, not the file name |
| `spat-melo-midi-15-xpand-2-1` | Melos - melo midi | 8 | 155 | Eb minor | 2 voices, chords with a top line: 3, 6, 2, 1, 7, b6 (Xpand!2 1) — root read from the pitches, not the file name |
| `spat-melo-midi-16-kontakt-7-1` | Melos - melo midi | 8 | 155 | D minor | 2 voices, chords with a top line: 4, b7, b3, b2, 1, 6 (Kontakt 7 1) — root read from the pitches, not the file name |
| `speed-a-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | A minor | 4 voices, chords with a top line: 1, b3, 4, 2, b6, b7, 5 (FL Keys 1) |
| `step-on-me-f-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | F minor | 7 voices, chords with a top line: b3, 2, 4, 5, b7, b6, 1 (FL Keys 1) |
| `tall-f-minor-spat-srx-piano-2-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | F minor | 5 voices, chords with a top line: 5, 4, b6, 1, 2, b3 (SRX PIANO 2(VST2 64bit) 1) |
| `time-g-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | G minor | 3 voices, chords with a top line: b3, 2, 4, b6, 5 (FL Keys 1) |
| `tourus-b-minor-spat-m400-string-section-1` | MAGMA Vol. II - Free Drill Midi Kit | 15 | 143 | B minor | 3 voices, chords with a top line: 5, 2, b3, 1, 4 (M400 String Section 1) |
| `villan-c-minor-spat-kontakt-7-2-1` | MAGMA Vol. II - Free Drill Midi Kit | 16 | 143 | C# minor | 3 voices, chords with a top line: b3, 2, 1, 5, 4, b6, b7 (Kontakt 7 #2 1) |
| `violin-e-minor-spat-srx-orchestra-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 140 | E minor | 3 voices, chords with a top line: b7, b5, 1 (SRX ORCHESTRA(VST2 64bit) 1) |
| `wait-e-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 8 | 143 | E minor | 4 voices, chords with a top line: 4, 2, 1, b6 (Xpand!2 1) |
| `walk-c-minor-midi-spat-fl-keys-1` | Drill Melodies (MIDI) | 8 | 140 | C minor | 5 voices, chords with a top line: b3, b7, 5, 4, 1, b6 (FL Keys 1) |
| `work-d-minor-spat-srx-strings-vst2-64bit-2-1` | MAGMA Vol. II - Free Drill Midi Kit | 8 | 152 | D minor | 4 voices, chords with a top line: b3, 2, 4, 5, 1 (SRX STRINGS(VST2 64bit) #2 1) |
| `york-f-minor-spat-srx-world-vst2-64bit-1` | MAGMA Vol. II - Free Drill Midi Kit | 4 | 95 | F minor | 2 voices, chords with a top line: 5, 2, b6, b3 (SRX WORLD(VST2 64bit) 1) |
| `you-f-minor-midi-spat-xpand-2-1` | Drill Melodies (MIDI) | 8 | 145 | F# minor | 4 voices, chords with a top line: 5, b6, 7, 4, b3 (Xpand!2 1) |
| `zen-e-minor-midi-spat-xpand-2-2-1` | Drill Melodies (MIDI) | 8 | 143 | E minor | 5 voices, chords with a top line: 5, b6, 4 (Xpand!2 #2 1) |

## One-shots

| one-shot | pack | pitch | hits | what it is |
|---|---|---|---|---|
| `@spat - cs midi 01` | PHYSIS Drill Midi Kit 2023 | C | 74 | Hi Hats |
| `@spat - cs midi 02` | PHYSIS Drill Midi Kit 2023 | C | 86 | Hi Hats |
| `@spat - cs midi 03` | PHYSIS Drill Midi Kit 2023 | C, D | 72 | Hi Hats |
| `@spat - cs midi 04` | PHYSIS Drill Midi Kit 2023 | C, D | 86 | Hi Hats |
| `@spat - cs midi 05` | PHYSIS Drill Midi Kit 2023 | C | 50 | Hi Hats |
| `@spat - cs midi 06` | PHYSIS Drill Midi Kit 2023 | C, Eb | 100 | Hi Hats |
| `@spat - cs midi 07` | PHYSIS Drill Midi Kit 2023 | C | 80 | Hi Hats |
| `@spat - cs midi 08` | PHYSIS Drill Midi Kit 2023 | G, C, Eb | 104 | Hi Hats |
| `@spat - cs midi 09` | PHYSIS Drill Midi Kit 2023 | C | 46 | Hi Hats |
| `@spat - cs midi 10` | PHYSIS Drill Midi Kit 2023 | C, D | 92 | Hi Hats |
| `@spat - cs midi 11` | PHYSIS Drill Midi Kit 2023 | C | 53 | Hi Hats |
| `@spat - cs midi 12` | PHYSIS Drill Midi Kit 2023 | C, Eb | 84 | Hi Hats |
| `@spat - cs midi 13` | PHYSIS Drill Midi Kit 2023 | B, C, Eb | 102 | Hi Hats |
| `@spat - cs midi 14` | PHYSIS Drill Midi Kit 2023 | C | 74 | Hi Hats |
| `@spat - cs midi 15` | PHYSIS Drill Midi Kit 2023 | C, D | 112 | Hi Hats |
| `@spat - cs midi 16` | PHYSIS Drill Midi Kit 2023 | C, D | 56 | Hi Hats |
| `@spat - cs midi 17` | PHYSIS Drill Midi Kit 2023 | C | 80 | Hi Hats |
| `@spat - cs midi 18` | PHYSIS Drill Midi Kit 2023 | F#, C, Eb | 36 | Hi Hats |
| `@spat - cs midi 19` | PHYSIS Drill Midi Kit 2023 | C | 43 | Hi Hats |
| `@spat - cs midi 20` | PHYSIS Drill Midi Kit 2023 | C | 76 | Hi Hats |
| `@spat - cs midi 21` | PHYSIS Drill Midi Kit 2023 | G, Ab, A, Bb, C, C#, Eb | 120 | Hi Hats |
| `@spat - cs midi 22` | PHYSIS Drill Midi Kit 2023 | C | 46 | Hi Hats |
| `@spat - cs midi 23` | PHYSIS Drill Midi Kit 2023 | A, Bb, C | 75 | Hi Hats |
| `@spat - cs midi 24` | PHYSIS Drill Midi Kit 2023 | C | 46 | Hi Hats |
| `@spat - cs midi 25` | PHYSIS Drill Midi Kit 2023 | Ab, Bb, C, C#, Eb, E | 136 | Hi Hats |
| `@spat - cs midi 26` | PHYSIS Drill Midi Kit 2023 | F#, Ab, Bb, B, C, Eb, E | 132 | Hi Hats |
| `@spat - cs midi 27` | PHYSIS Drill Midi Kit 2023 | C | 50 | Hi Hats |
| `@spat - cs midi 28` | PHYSIS Drill Midi Kit 2023 | Ab, A, Bb, B, C, Eb | 110 | Hi Hats |
| `@spat - cs midi 29` | PHYSIS Drill Midi Kit 2023 | C | 46 | Hi Hats |
| `@spat - kick midi 01` | PHYSIS Drill Midi Kit 2023 | C | 15 | Kicks |
| `@spat - kick midi 02` | PHYSIS Drill Midi Kit 2023 | C | 13 | Kicks |
| `@spat - kick midi 03` | PHYSIS Drill Midi Kit 2023 | C | 16 | Kicks |
| `@spat - kick midi 04` | PHYSIS Drill Midi Kit 2023 | B | 14 | Kicks |
| `@spat - kick midi 05` | PHYSIS Drill Midi Kit 2023 | C | 20 | Kicks |
| `@spat - kick midi 06` | PHYSIS Drill Midi Kit 2023 | C | 17 | Kicks |
| `@spat - perc midi 01` | PHYSIS Drill Midi Kit 2023 | C | 14 | Percs |
| `@spat - perc midi 02` | PHYSIS Drill Midi Kit 2023 | C | 4 | Percs |
| `@spat - perc midi 03` | PHYSIS Drill Midi Kit 2023 | A, C, F, Ab, C, D, F | 31 | Percs |
| `@spat - snare 01` | PHYSIS Drill Midi Kit 2023 | C | 11 | Snares |
| `@spat - snare 02` | PHYSIS Drill Midi Kit 2023 | C | 11 | Snares |
| `@spat - snare 03` | PHYSIS Drill Midi Kit 2023 | C | 8 | Snares |
| `@spat - snare 04` | PHYSIS Drill Midi Kit 2023 | C | 13 | Snares |
| `@spat - snare 05` | PHYSIS Drill Midi Kit 2023 | C | 12 | Snares |
| `@spat - snare 06` | PHYSIS Drill Midi Kit 2023 | C | 10 | Snares |
| `@spat - snare 07` | PHYSIS Drill Midi Kit 2023 | C | 12 | Snares |
| `@spat - snare 08` | PHYSIS Drill Midi Kit 2023 | C | 11 | Snares |
| `@spat - snare 09` | PHYSIS Drill Midi Kit 2023 | C | 10 | Snares |
| `@spat - snare 10` | PHYSIS Drill Midi Kit 2023 | C | 14 | Snares |
| `@spat - snare 11` | PHYSIS Drill Midi Kit 2023 | C | 19 | Snares |
| `@spat - snare 12` | PHYSIS Drill Midi Kit 2023 | C | 11 | Snares |
| `@spat - snare 13` | PHYSIS Drill Midi Kit 2023 | C | 12 | Snares |
| `@spat - snare 14` | PHYSIS Drill Midi Kit 2023 | C | 11 | Snares |
| `@spat - snare 15` | PHYSIS Drill Midi Kit 2023 | C | 16 | Snares |
| `@spat - snare 16` | PHYSIS Drill Midi Kit 2023 | C | 10 | Snares |
| `@spat - snare 17` | PHYSIS Drill Midi Kit 2023 | C | 12 | Snares |

## Sources

- Wikipedia contributors, "UK drill", Wikipedia, read 12 December 2026:
  https://en.wikipedia.org/wiki/UK_drill — the 3+3+2 hats, the snare on beat four every two
  bars, the sliding bass, the hard kicks, the dark melodies, and the 138–151 BPM tempo.
- Wikipedia contributors, "Drill music", Wikipedia, read 12 December 2026:
  https://en.wikipedia.org/wiki/Drill_music — the production side: synth brass and bell melodic
  elements, the crash cymbal, busy snare drum patterns, and UK drill's 808 slides and sped-up
  tresillo hi-hats.
- The eleven packs the patterns were converted from (the publisher, title and link for each, with
  the terms as they were read, are in `NOTICE.md`):
  - The Sonic Secrets, "Drill Drum MIDI" (10 files) and "Drill 808 (slides)" (4 files)
  - Clark Audio, "Drill 808 MIDIs" (14 files) and "Drill HiHat MIDI" (5 files)
  - Digit Sounds, "Free Drill Drums MIDI Pack 01" (27 files)
  - @spat, "PHYSIS Drill Midi Kit 2023" (55 one-shots), "MAGMA Vol. II - Free Drill Midi Kit"
    (24), "808 MIDI pack" (26), "Drill Melodies (MIDI)" (25) and "Melos - melo midi" (16)
  - BVKER, "Drill Essentials (Demo)" (9 files)

Each converted pattern carries the source file it was read from and that file's SHA-256, in
`patterns/manifest.json` and in the pattern's own `source` and `source_sha256` fields.
