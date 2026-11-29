# Fetch record: Hard Techno Corpus, beat table of *See Me Coming*

| Field | Value |
|---|---|
| Resource | Hard Techno Corpus: annotations of the tracks of a DJ set by Samuel Moriero |
| Creator | Johannes Hentschel |
| Repository | <https://github.com/MusicalForm/techno_corpus> (private) |
| Commit | `0032196c8cf3c0cbfccf9cd9e06691d251192279` (2026-08-26), the checkout the file was copied from; the file was last changed in `1d65d9429e720d78c5d4e9e28126fc425345409f` (2026-08-06) |
| Path in the repository | `annotations/01. See Me Coming.beats.csv` |
| Copied | 2026-11-29, from the local clone `~/git/techno_corpus`, byte-identical to the file at that commit |
| Licence as stated | none; the repository has no licence file. Published here by its author as test data |

## What the file is

One row per beat of the Rekordbox beat grid of the track *See Me Coming*
(Nico Moreno, Samuel Moriero), written by the repository's notebook
`notebooks/rekordbox_xml.ipynb` from the track's `TEMPO` row in the
Rekordbox XML export: `<TEMPO Inizio="0.082" Bpm="160.00" Metro="4/4"
Battito="3"/>`, extended to the track's `TotalTime="256"`. That export is
the file `audio/moriero_dj_set/rekordbox.xml` of this repository's `audio`
corpus (the techno corpus replaced its own copy with it in `fbffbc1`); it is
not copied here.

Columns: `time` (seconds, three decimals), `beat_str` (`measure|beat`),
`beat` (running count from 1), `beat_in_measure`, `is_first_in_measure`
(`true`/`false`), `measure` (0 before the first downbeat), `tempo` (bpm).
683 rows, from `0.082,0|3,1,3,false,0,160.000` to
`255.832,171|1,683,1,true,171,160.000`. Checked on the copy date: every
row equals the grid computed exactly from the `TEMPO` row (time
`0.082 + (n − 1) · 0.375`, beat in measure `(n + 1) mod 4 + 1`).

Used for: reproducing a source beat grid from a meter, a start beat and a
steady tempo map.

## Files (SHA-256, size in bytes)

| File | SHA-256 | Size |
|---|---|---|
| `01. See Me Coming.beats.csv` | `f144b4f91c5fbb3e24836202fda8532d634652c627e5e474263b34b9e8627488` | 24,578 |
