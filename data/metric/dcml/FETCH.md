# Fetch record: DCML corpora, a Couperin courante and two Ravel *Miroirs*

| Field | `couperin_concerts` | `ravel_piano` |
|---|---|---|
| Resource | François Couperin – Concerts Royaux (A corpus of annotated scores) | Maurice Ravel – Piano Pieces (A corpus of annotated scores) |
| Creators (`CITATION.cff`) | Johannes Hentschel, Yannis Rammos, Markus Neuwirth, Martin Rohrmeier; annotators Eva-Maria Hamberger, Hanné Becker, Johannes Menke, Tobias Drewelius (`.zenodo.json`) | Johannes Hentschel, Yannis Rammos, Markus Neuwirth, Martin Rohrmeier |
| DOI (`CITATION.cff`) | [10.5281/zenodo.15027239](https://doi.org/10.5281/zenodo.15027239) | [10.5281/zenodo.14997064](https://doi.org/10.5281/zenodo.14997064) |
| Repository | <https://github.com/DCMLab/couperin_concerts> | <https://github.com/DCMLab/ravel_piano> |
| Tag and commit | `v2.3`, `49efcdd24c39d48bf009d60f8aa3bbc1a1d9713a` (2025-04-27), equal to `origin/main` as last fetched | `v2.6`, `5a97ccee5383a87dc38688733a59dba499ef44d9` (2025-04-27), equal to `origin/main` as last fetched |
| Licence as stated | CC BY-NC-SA 4.0 (README, `.zenodo.json`) | CC BY-NC-SA 4.0 (README, `.zenodo.json`) |

Source of the copies: the clones `~/git/meta_repositories/distant_listening_corpus/{couperin_concerts,ravel_piano}`,
read at the tags with `git show`; the same files in
`~/git/meta_repositories/all_subcorpora/` are byte-identical. Copied
2026-11-29. Taken, byte-identical and under the repositories' paths: for each
piece the score `MS3/<piece>.mscx` (MuseScore 3) and the tables
`measures/<piece>.measures.tsv` and `notes/<piece>.notes.tsv` with their
Frictionless descriptors (`*.resource.json`). `metadata.tsv` in each folder is
an extract made here: the header and the pieces' rows of the corpus's
`metadata.tsv`, unchanged. Not taken: the `chords/` and `harmonies/` tables,
`reviewed/`, the PDFs, every other piece.

## Contents

**`couperin_concerts/…/c11n04_courante`** (Concert No. 11, Courante). The
score stores the signature 6/4 and prints 3/2 (`<sigN>6</sigN>
<sigD>4</sigD>` with `<textN>3</textN> <textD>2</textD>`, on both staves).
21 measure counts (`mc`), measure numbers (`mn`) 0 to 18: `mc` 1 is a
pickup of an eighth (`act_dur` 1/8, `mc_offset` 11/8); measure 7 is split
at a repeat into `mc` 8 (11/8) and `mc` 9 (1/8); measure 16 has two endings,
`mc` 18 (first ending, 11/8) and `mc` 19 (second, 3/2); the last measure,
`mc` 21, holds 11/8. Every other measure holds 3/2.

**`ravel_piano/…/Ravel_-_Miroirs_I._Noctuelles`**. 132 measures, `mc`
equal to `mn`, no pickup, no repeats. 33 signatures (`metadata.tsv`,
`TimeSig`: `1: 3/4, 13: 3/8, 14: 5/8, 16: 6/8, 21: 2/4, 23: 3/8, 24: 2/4,
26: 3/8, 27: 5/8, 30: 2/4, 31: 5/8, 33: 6/8, 37: 5/4, 39: 3/4, 41: 5/4,
42: 3/4, 45: 5/4, 46: 3/4, 51: 5/4, 52: 4/4, 53: 5/4, 55: 3/4, 97: 3/8,
98: 6/8, 105: 2/4, 107: 3/8, 108: 2/4, 110: 3/8, 111: 5/8, 114: 2/4,
115: 5/8, 117: 6/8, 122: 3/4`). The 6/8 at measures 16 and 98 is stored
6/8 and printed as the pair "6/8 3/4" (`<textN>6  3</textN>
<textD>8  4</textD>`); the 6/8 at 33 and 117 is printed as 6/8 alone.
Measures whose content differs from their signature (`act_dur`): 19 (1 in
6/8), 31 (7/8 in 5/8), 36 (21/16 in 6/8), 51 (21/16 in 5/4), 103 (1 in
6/8), 115 (7/8 in 5/8), 120 (3/2 in 6/8), 121 (41/16 in 6/8).

**`ravel_piano/…/Ravel_-_Miroirs_IV._Alborada_del_gracioso`**. 229
measures, `mc` equal to `mn`, no pickup, no repeats. 17 signatures, none
with a printed text of its own: `1: 6/8, 30: 3/8, 31: 9/8, 35: 6/8, 36:
9/8, 41: 6/8, 71: 3/4, 125: 9/8, 131: 6/8, 156: 9/8, 168: 6/8, 170: 9/8,
172: 6/8, 213: 9/8, 216: 6/8, 218: 3/8, 219: 6/8`. Measures whose content
differs from their signature: 58 (7/8 in 6/8), 70 (1 in 6/8), 71, 72, 74,
80, 86, 88 and 96 (7/8 in 3/4), 191 (7/8 in 6/8), 195 (13/16 in 6/8), 228
and 229 (7/8 in 6/8).

Used for: the same bars under a stored and a printed signature (two
readings, or two meters overlapping in one reading), and changing meters.

## Files (SHA-256, size in bytes)

| File | SHA-256 | Size |
|---|---|---|
| `couperin_concerts/MS3/c11n04_courante.mscx` | `3f49a56fb20a19fa2486138824d4c71419d4366ef906394e855aa8ca104ddf5c` | 142,440 |
| `couperin_concerts/measures/c11n04_courante.measures.tsv` | `64d22fa3699f80bb04cc67645fc03cae5f853bbceb42666832538b77c2966e88` | 1,182 |
| `couperin_concerts/measures/c11n04_courante.measures.resource.json` | `bfb67b5814a312b8e3cf940bbdbd1b43520d3f5897daa99970aa2bdb4b004018` | 865 |
| `couperin_concerts/notes/c11n04_courante.notes.tsv` | `4e6259c6b4555568cf96c5ef1a274925172f6b9fc81f6392b2d96aba23ec7a7d` | 16,113 |
| `couperin_concerts/notes/c11n04_courante.notes.resource.json` | `cefcca7177927dac5540236b3b270be829a05517970af23843124372b97641b9` | 856 |
| `couperin_concerts/metadata.tsv` | `a2b83329e73b9ed0fed6503a6013a2f1f37eff7a833ba20f52cbcb4ae6257dea` | 1,111 |
| `ravel_piano/MS3/Ravel_-_Miroirs_I._Noctuelles.mscx` | `a58f3c455f9171d07aabeab0475c6bfa15ae74e677a9025acf4e5e5a46a9690b` | 1,338,098 |
| `ravel_piano/MS3/Ravel_-_Miroirs_IV._Alborada_del_gracioso.mscx` | `1212e358a719cd90e2692153a4c98228ce8aa5193133bc2d1556bf57a5df3157` | 1,655,965 |
| `ravel_piano/measures/Ravel_-_Miroirs_I._Noctuelles.measures.tsv` | `26298a585667d73e018799e19331d967c25f18008e6ef3151739b6ac80467bc0` | 5,190 |
| `ravel_piano/measures/Ravel_-_Miroirs_I._Noctuelles.measures.resource.json` | `5fbcaff29cf20c1bdd8596275d560b95a1d1b04cf7508275b4de0d02bd9d4b28` | 882 |
| `ravel_piano/measures/Ravel_-_Miroirs_IV._Alborada_del_gracioso.measures.tsv` | `39827d9cf99cfa0bae136e82ee011adedef00ae05cfcda0afae09d250d4bdeac` | 8,534 |
| `ravel_piano/measures/Ravel_-_Miroirs_IV._Alborada_del_gracioso.measures.resource.json` | `8f5959cdf3a9f871512e7384d54daa00f89eccfc0cfcdab9ba3753c75c2ca9b1` | 906 |
| `ravel_piano/notes/Ravel_-_Miroirs_I._Noctuelles.notes.tsv` | `b83729370a4a9f8edc182ba19d465742363e67811a53a261f1c87fcf61bedb1b` | 213,019 |
| `ravel_piano/notes/Ravel_-_Miroirs_I._Noctuelles.notes.resource.json` | `a29120809b9207892a4cd488923e281d4f9211fd297d80ac6a4105df4681edbb` | 873 |
| `ravel_piano/notes/Ravel_-_Miroirs_IV._Alborada_del_gracioso.notes.tsv` | `5baefba19c42b6d638b6d1647dd22f072ba37d233288c70e9bf21f0f83601253` | 335,936 |
| `ravel_piano/notes/Ravel_-_Miroirs_IV._Alborada_del_gracioso.notes.resource.json` | `188ae2d52f4b2dd90504cd15fc53b739228caf37f25e9b6a7535bcfba20376d6` | 897 |
| `ravel_piano/metadata.tsv` | `8860023a29c5ea9a1702f40f8642ff7e771bd2427f07d9351bb351fddeade99f` | 2,726 |
