# Metric maps: sources of meters, beats and hypermeters

Files from which metric maps are read or against which they are checked:
beat grids of recordings, annotated beat tables, a form analysis read as
hypermeter, analyses counting different beats in one bar, and scores whose
stored signatures differ from what they print. Each folder holds the files of
one source and a `FETCH.md` stating where they came from (repository,
commit, path, date), their licence, what was changed, and their SHA-256.

| Folder | Files | Used for | Licence |
|---|---|---|---|
| `techno_corpus/` | `01. See Me Coming.beats.csv`: 683 beats of a Rekordbox grid | a source grid reproduced from a meter, a start beat and a steady tempo | none stated; the author's |
| `tilia_analyses/` | `bass_kick.tla`, `ao_céu.tla`, `bye_bye.tla`: TiLiA beat and form timelines of three hard-techno tracks | hypermeter read from a form hierarchy on a recording | none stated; the author's (paths anonymised, see `FETCH.md`) |
| `rwc_annotations/` | `RWC_C025B.csv`: 108 annotated beats of Bach's C-major fugue, BWV 846 | beats counted without a note value; an observed tempo | CC BY-NC 4.0 |
| `when_in_rome/` | `K280/3/`: two RomanText analyses and the score of Mozart K. 280/iii | fast and slow 3/8 in one bar; a pickup as a start beat | CC BY-SA 4.0 and CC BY-NC-SA 4.0 |
| `dcml/` | `couperin_concerts/` (*Courante*, Concert No. 11) and `ravel_piano/` (*Noctuelles*, *Alborada del gracioso*): scores, measure and note tables | stored against printed signatures; changing meters | CC BY-NC-SA 4.0 |

## Sources used but not copied

- **The Rekordbox export** of *See Me Coming* (its `TEMPO` row) is
  `audio/moriero_dj_set/rekordbox.xml` of the `audio` corpus; the hard-techno
  tracks' Rekordbox grids are `audio/hard_techno/rekordbox_data.xml` there.
- **Chopin, Nocturne Op. 9 No. 2** (meter changes, a pickup, a stretch
  without beats) is the `performance_precision` corpus.
- **`analysis_DT.txt`** of When in Rome's K. 280/iii is not redistributed:
  no licence is stated for it. `when_in_rome/FETCH.md` gives its commit,
  URL and checksum; the slow-3/8 reading it states is also stated by
  `analysis_automatic.rntxt`, which is here.

## Credit

Johannes Hentschel (techno and TiLiA annotations); the rwc-music project,
Stefan Balke and Arda Özgün (RWC 2.0 Annotations); Mark Gotham, Gianluca
Micchi, Néstor Nápoles López and Malcolm Sailor (When in Rome); Johannes Hentschel, Yannis Rammos, Markus
Neuwirth, Martin Rohrmeier and the DCML annotators (DCML corpora). Full
attributions are in each `FETCH.md`.
