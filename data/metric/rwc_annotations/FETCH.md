# Fetch record: RWC 2.0 Annotations, beats of RWC_C025B

| Field | Value |
|---|---|
| Resource | RWC 2.0 Annotations: curated annotations for the RWC Music Database, re-released under a Creative Commons licence |
| Creators | the rwc-music project; beat annotations based on the AIST annotations, merged with the beat_this annotations and checked by Stefan Balke and Arda Özgün (2025-10, `01_annotations_preprocessed/beats/README.md`). Publication: <https://transactions.ismir.net/articles/10.5334/tismir.326> |
| Repository | <https://github.com/rwc-music/rwc-annotations> |
| Commit | `0a1a6c31dbe73a7f5d44f7caef8cd0999402a4c2` (2026-06-26, branch `main`), the checkout copied from; the beat file was last changed in `614b9d643697a9d448251973ee1e899994d69adf` (2026-01-16) |
| Source of the copy | the local clone `/run/media/laser/laser/tta_datasets/RWC_annotations_github` |
| Copied | 2026-11-29 |
| Licence as stated | CC BY-NC 4.0 (`LICENSE`, copied unchanged) |

Taken: `01_annotations_preprocessed/beats/RWC-C/RWC_C025B.csv` and
`LICENSE`, byte-identical. `metadata_RWC_C025B.csv` is an extract made here:
the header and the row `RWC_C025B` of the repository's `metadata.csv`,
unchanged. The audio (RWC 2.0, <https://zenodo.org/records/17177919>) is not
part of this corpus.

## Contents

Johann Sebastian Bach, *The Well-Tempered Clavier*, Book 1, No. 1 in C
major, BWV 846, Fugue; Atsuko Watanabe, harpsichord (RWC Classical, CD 4,
track 14).

`RWC_C025B.csv`: semicolon-separated, header `t;beat`, then 108 lines of a
beat time in seconds (three decimals) and its label in the bar (1 the
downbeat), from `0.590;2` to `125.550;1`. The labels run 2, 3, 4, 1, 2, …
without a break: three beats before the first downbeat, 26 bars of four,
and the final downbeat. Unix line ends, a final line end. The file states no
note value for its beats.

Used for: a meter with an unknown pulse, a start beat and an observed tempo
map that give back the file line for line.

## Files (SHA-256, size in bytes)

| File | SHA-256 | Size |
|---|---|---|
| `RWC_C025B.csv` | `dde6345fe13dfc9313d788997e8e72fe7ddc17147e9f778425291af0e3669408` | 990 |
| `LICENSE` | `3711f963c05d0be80d53e5923308a6dee31b203da23435c9cfb7c7b6e4dd5e19` | 19,346 |
| `metadata_RWC_C025B.csv` | `702a2c956c14cf1371c38ece26b8d9e6fe4b5e82fdf77bc72f4baf8c799f6c84` | 410 |
