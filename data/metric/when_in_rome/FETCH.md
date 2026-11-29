# Fetch record: When in Rome, Mozart K. 280, third movement

| Field | Value |
|---|---|
| Resource | When in Rome: a meta-corpus of functional harmony |
| Creators | Mark Gotham, Gianluca Micchi, Néstor Nápoles López, Malcolm Sailor (TISMIR 6(1), 150–166, 2023, [doi:10.5334/tismir.165](https://doi.org/10.5334/tismir.165)) |
| Repository | <https://github.com/MarkGotham/When-in-Rome> |
| Commit | `1c61fe41b8c2910296d7d2bcbf6476c7c1f2fe35` (2026-05-27, branch `master`) |
| Source of the copy | the local clone `~/git/When-in-Rome`, read from `origin/master` with `git show` (the clone has another branch checked out) |
| Path in the repository | `Corpus/Piano_Sonatas/Mozart,_Wolfgang_Amadeus/K280/3/`, kept here as `K280/3/` |
| Copied | 2026-11-29 |

Taken, byte-identical: `analysis.txt`, `analysis_automatic.rntxt`,
`score.mxl`. Not taken: `analysis_DT.txt` (licence below), `remote.json`
(links to the DCML sources) and `Working/DCML_analysis.tsv` (the table
`analysis.txt` was converted from).

## Licences

When in Rome's README ("Licence"): new content, the conversion of existing
analyses included, is under CC BY-SA 4.0; for analyses that originated
elsewhere, "refer to the original source for licence". The repository has no
licence file.

| File | Origin | Licence |
|---|---|---|
| `analysis.txt` | converted automatically from the DCML corpus *The Annotated Mozart Sonatas* (`K280-3.tsv`, <https://github.com/DCMLab/mozart_piano_sonatas>), as its header states | CC BY-NC-SA 4.0, as its header states |
| `analysis_automatic.rntxt` | AugmentedNet v1.9.1 (<https://github.com/napulen/AugmentedNet>), made for When in Rome | CC BY-SA 4.0 (new content) |
| `score.mxl` | MuseScore 3.6.2 export (2022-08-05) of the DCML score `MS3/K280-3.mscx` | CC BY-NC-SA 4.0 (the DCML corpus) |
| `analysis_DT.txt`, not copied | Yosef Goldenberg, proof-read by Dmitri Tymoczko and David Castro; from Tymoczko's collection of RomanText analyses, in that format originally | none stated, here or at its source; therefore not redistributed |

`analysis_DT.txt` at that commit: SHA-256
`2381c44d29bb40042cb575c7badcc24d070db14a937d028b48d7e226c0aebb5f`, 1,410
bytes, <https://raw.githubusercontent.com/MarkGotham/When-in-Rome/1c61fe41b8c2910296d7d2bcbf6476c7c1f2fe35/Corpus/Piano_Sonatas/Mozart,_Wolfgang_Amadeus/K280/3/analysis_DT.txt>.
Its first chord is `m0 b3 F: I` under `Time signature: 3/8`, the statement
`analysis_automatic.rntxt` makes too.

## Contents

Wolfgang Amadeus Mozart, Piano Sonata No. 2 in F major, K. 280, third
movement (Presto), 3/8.

- `score.mxl`: 192 measures, numbered 0 to 190 plus `X1`; measure 0 is a
  pickup of one eighth (`implicit="yes"`); measure 77 (a quarter) and `X1`
  (an eighth, `implicit="yes"`) are one bar split at a repeat (backward
  repeat after 77, forward repeat before `X1`); measure 190
  holds a quarter.
- `analysis.txt`: the DCML analysis, beats counted in dotted quarters
  (one beat to the 3/8 bar); first chord `m0 b1.67 F: I`.
- `analysis_automatic.rntxt`: beats counted in eighths (three to the bar);
  first chord `m0 b3 F: I`.

Used for: one bar under two beat roles, fast and slow 3/8, and the pickup
as a start beat of each.

## Files (SHA-256, size in bytes)

| File | SHA-256 | Size |
|---|---|---|
| `K280/3/analysis.txt` | `0b91a073cd0db4da1d63f9b076c8ff3451b014441187d817481b6c089e4339db` | 2,090 |
| `K280/3/analysis_automatic.rntxt` | `091c20ddabf36570841acb426fead4970eb2cee41f2ea83ecbf9bd375b3dfe6b` | 1,811 |
| `K280/3/score.mxl` | `6acff3811c7ec6073d47181de44fff090f4387776a8546af1035c7bd3d41bb06` | 21,336 |
