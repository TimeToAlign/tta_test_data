# Fetch record: TiLiA analyses of three hard-techno tracks

| Field | Value |
|---|---|
| Resource | TiLiA analyses of *Bass Kick* (Samuel Moriero), *Ao Céu* (Vortek's) and *Bye Bye* (Luciid), all 2025, 160 bpm |
| Creator | Johannes Hentschel |
| Repository | <https://github.com/MusicalForm/tilia_analyses> (private), commit `437555f` (2026-03-19). The files lie in its submodule `techno_corpus` (<https://github.com/MusicalForm/techno_corpus>, private), which that commit pins at `0bfb9525f63c20833024e0a3513f2497d556f1c9` |
| Paths | `techno_corpus/tilia/bass_kick.tla`, `techno_corpus/tilia/ao_céu.tla`, `techno_corpus/tilia/bye_bye.tla` |
| Copied | 2026-11-29, with `git show 0bfb952:tilia/<name>.tla` in the local clone `~/git/tilia_analyses/techno_corpus` |
| Licence as stated | none; neither repository has a licence file. Published here by their author as test data |

## One change made here

The two path fields name a user folder of the machine the files were saved
on. In each file the string `C:/Users/hentschel` was replaced by `~`, twice
(in `file_path` and `media_path`); nothing else was changed. `media_path`
now reads `~/git/techno_corpus/audio/<track>`; the audio is not part of this
corpus. SHA-256 of the files as committed, before the change:

| File | SHA-256 at `0bfb952` | Size |
|---|---|---|
| `bass_kick.tla` | `d25efe40cfb2360513cd939b32e76433a18454b4bad650b9e77f512d090060ec` | 130,322 |
| `ao_céu.tla` | `b1c8880d9245b016ffb46cb8cd48cad07cc1fe9f182e7ef8c9824986f1bdeb61` | 147,845 |
| `bye_bye.tla` | `8507edc9617ea9067e3efb97b4f85a5fa6808b3fe469d37c817219e220ca93e4` | 155,479 |

## Contents

TiLiA 0.5.15 files. Each holds a beat timeline `Measures`, a hierarchy
timeline `Form`, a marker timeline `Markers` and a hierarchy timeline of
one unit for the key.

| File | Beats | First beat (s) | Last beat (s) | Measures | Form units by level 1–6 | Media length (s) |
|---|---|---|---|---|---|---|
| `bass_kick.tla` | 613 | 0.061 | 229.561 | 154 | 35, 21, 11, 7, 5, 1 | 231.079 |
| `ao_céu.tla` | 741 | 0.092 | 277.592 | 186 | 38, 23, 11, 7, 5, 1 | 279.336 |
| `bye_bye.tla` | 781 | 0.035 | 292.535 | 196 | 31, 27, 14, 9, 5, 1 | 294.266 |

In every file consecutive beats are 0.375 s apart (160 bpm), four to a
measure, measure 1 at the first beat; the last measure holds one beat. The
first beats equal the `Inizio` of the tracks' Rekordbox grids in
`audio/hard_techno/rekordbox_data.xml` (all `Battito="1"`).

Used for: hypermeter read from the form hierarchy of a recording on a
steady tempo map (*Bass Kick*); the other two analyses for the same
reading, once one is stated for them.

## Files (SHA-256, size in bytes, as published here)

| File | SHA-256 | Size |
|---|---|---|
| `bass_kick.tla` | `d95e2e9e1d11ec26bb3b8a1e26a445486499a533603aafc45ae168889cd887c3` | 130,288 |
| `ao_céu.tla` | `f55f7c50a323b92bb1fba78ecd4146362b6ae82e1ec80757de958969a3893af2` | 147,811 |
| `bye_bye.tla` | `03dbaa33b52ea1f6f426492fe4bb65f914c36fbdfc5f71c0f92afae143e1b5b5` | 155,445 |
