# NOTICE

The 220 patterns in this plugin were converted from 215 free drill MIDI files by five publishers,
in eleven packs. The packs are listed here with the terms as they were read on 12 December 2026.

| publisher | pack | where | terms as read | files converted |
|---|---|---|---|---|
| The Sonic Secrets | Drill Drum MIDI | https://thesonicsecrets.com/production/drum-pattern-midi-pack/ | Free for your own music, including beats you sell; the publisher asks that the files themselves are not resold or shared. | 10 |
| The Sonic Secrets | Drill 808 (slides) | https://thesonicsecrets.com/production/drum-pattern-midi-pack/ | Free for your own music, including beats you sell; the publisher asks that the files themselves are not resold or shared. | 4 |
| Clark Audio | Drill 808 MIDIs | https://clarkaudio.com/ | Free download; no licence text ships with the files. | 14 |
| Clark Audio | Drill HiHat MIDI | https://clarkaudio.com/ | Free download; no licence text ships with the files. | 5 |
| Digit Sounds | Free Drill Drums MIDI Pack 01 | https://digitalsounds.com/ | Free download; no licence text ships with the files. | 27 |
| @spat | PHYSIS Drill Midi Kit 2023 | https://spat.audio/ | Free download; no licence text ships with the files. | 55 |
| @spat | MAGMA Vol. II - Free Drill Midi Kit | https://spat.audio/ | Free download; no licence text ships with the files. | 24 |
| @spat | 808 MIDI pack | https://spat.audio/ | Free download; no licence text ships with the files. | 26 |
| @spat | Drill Melodies (MIDI) | https://spat.audio/ | Free download; no licence text ships with the files. | 25 |
| @spat | Melos - melo midi | https://spat.audio/ | Free download; no licence text ships with the files. | 16 |
| BVKER | Drill Essentials (Demo) | https://bvker.com/ | Demo pack; no licence text ships with the files. | 9 |

215 source files, 220 patterns: five of the files became more than one pattern — four Sonic
Secrets 808 files became a bass and a drum pattern each, and one @spat file carrying both a chord
set and a melody became two — and the counts above are the source files, not the patterns.

## What is in this repository, and what is not

**In it:** the converted pattern data — the grooves, the bass lines, the melodies and the one-shots,
as JSON the music-skill can read, each with the name, the tempo, the bar count, the notes and the
provenance of the file it came from.

**Not in it:** the source MIDI files themselves. Each one is named in `patterns/manifest.json`
together with the SHA-256 it had when it was read, so the conversion can be checked against the
original. The Sonic Secrets' terms ask that their files themselves are not resold or shared, which
is why they are cited rather than copied; the other publishers ship no licence text with the files,
and their files are cited in the same way, so that the rule is one rule for every pack.

The plugin's own code and prose are MIT licensed: see `LICENSE`.
