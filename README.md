# IonVar — ion-channel missense variant interpretation

**Moldenhauer Lab, Universidad Santo Tomás, Chile**

IonVar is a web tool and a label set for interpreting missense variants in human
ion-channel proteins. For a variant written as a gene symbol and a one-letter change
(for example `SCN2A R1882Q`), it reports two things, kept strictly apart:

1. **Pathogenicity** — the published AlphaMissense score for that exact substitution,
   shown as it is, with its benign / ambiguous / pathogenic bands. IonVar does not
   recompute it and does not modify it.
2. **Mechanism** — whether the change is more likely to be a **gain of function** or a
   **loss of function**, either read off the curated label set when the variant has been
   measured in the laboratory, or predicted by a per-family model when it has not.

The tool also shows every published measured variant in the same gene, a topology map of
the protein with the queried position marked, the 19 alternative substitutions at that
position, the reference sequence and MANE Select transcript the numbering is based on, and
a world map of the laboratories that measured variants in that channel.

Everything the tool shows that comes from a real experiment links to the publication.

---

## Table of contents

- [What this repository contains](#what-this-repository-contains)
- [The tool](#the-tool)
- [The label set](#the-label-set)
- [Method, step by step](#method-step-by-step)
- [How it was validated](#how-it-was-validated)
- [What it cannot do](#what-it-cannot-do)
- [Reproducing the results](#reproducing-the-results)
- [Auditing the work](#auditing-the-work)
- [Reporting an error](#reporting-an-error)
- [Citation and licence](#citation-and-licence)

---

## What this repository contains

```
herramienta/          the tool itself (static page: index.html + data files)
datos/                the label set, the measurements, and every backup of both
revision/             one folder per revision round (v18 … v59), with its scripts
resultados/           the running technical report, version by version
auditoria/            the audit record: protocol, state, addenda, supplements
entorno/              the file manifest (SHA-256 of every file) and run scripts
barrido/              the literature sweep and its pending/discarded lists
```

Every round of work has its own folder under `revision/`, holding the scripts that were
run, the protocol written **before** the work, and a seal file with the fingerprints of
whatever was sealed. Every file in the project is listed with its SHA-256 in
`entorno/MANIFIESTO.sha256` (2,585 files: the whole project except the caches, the manifest itself and the Zenodo package, which is a copy of files already listed), and the fingerprint of that manifest is in
`entorno/MANIFIESTO.huella`. Nothing is deleted: a file that is replaced is first copied
to `<name>_antes_v<NN>.<ext>`.

## The tool

`herramienta/` holds a single static page with no server and no backend:

| File | What it is |
|---|---|
| `index.html` | the whole interface and all of its logic |
| `index.json` | metadata: genes, sequences, labels, per-family performance, notices |
| `am.js` | AlphaMissense scores, one byte per substitution, base64 |
| `mech.js` | the mechanism grid, one byte per substitution, base64 |
| `labs.json` | the world map of laboratories, fetched only when a query needs it |

The page runs entirely in the reader's browser. It sends nothing anywhere and stores
nothing about a query.

**Covered proteins.** 384 ion-channel and channel-associated proteins carry AlphaMissense
scores. 138 genes in **12 families** carry a mechanism model: BK, CLC, Cav, GABA-A, GRIN,
HCN, K2P, Kir, Kv, Nav, Orai/STIM and RyR. A gene outside those families returns
pathogenicity and the published labels, and says plainly that no mechanism model serves it.
TRP channels are **not** served by a mechanism model.

**Numbering.** Every position in the tool, in the label set and in the model is numbered on
the canonical UniProt isoform (`-1`) of the protein. The tool names that accession and the
MANE Select RefSeq transcript for each gene, and warns when the MANE transcript codes a
different isoform, because a position taken from a clinical report written on another
transcript may then not be the same residue.

## The label set

`datos/mecanismo_conjunto_v12.csv` — **5,045 labelled variants in 196 genes**:

- **2,318 measured in the laboratory**, read from the publication that measured them
  (patch-clamp or another functional measurement);
- **2,727 inferred from the clinical phenotype**, which the tool marks as such on every
  screen and which the models down-weight.

Each label records the gene, the position, both amino acids, the direction
(**1 = gain of function, 0 = loss of function**), the publication, the class of that source
(the work that measured it / a third-party compilation / a review / a preprint or thesis)
and whether the direction was measured in a laboratory or inferred from the phenotype.

The set is the result of repeated adversarial curation. Rounds v41 to v62 removed labels
whose publication turned out to be about another gene, whose direction the publication did
not actually state, whose position came from a different isoform, or whose match was a
frameshift rather than the missense change; and corrected labels whose direction was
backwards. They also returned labels that an earlier round had removed for a reason that
turned out to be wrong, and added measured variants that the literature sweep had never
extracted (rounds v47, v61 and v62: publications that number residues in a non-canonical
isoform). Each removal and each correction is recorded, with the quoted sentence from the
publication, in `datos/cambios_v*.csv` and in the addenda of
`resultados/version-20-herramienta.md`. The set went from 5,371 to 5,045 labels in the
process. **No label was ever removed because it disagreed with the model.**

## Method, step by step

### 1. Pathogenicity

AlphaMissense's published scores for human proteins are mapped onto the canonical UniProt
sequence of every covered gene and stored as one byte per substitution
(`p = (byte − 1) / 254`). The tool reads the byte at `(pos − 1) × 20 + index(alt)` and shows
the score with AlphaMissense's own class boundaries. Nothing is refitted.

### 2. Features for the mechanism model

Each variant is described by 24 features:

- **Position and protein**: relative position in the sequence, protein length.
- **Substitution**: Grantham distance, BLOSUM score, and the change in
  hydrophobicity, volume, charge and polarity, plus the values of the two residues.
- **Topology**, from UniProt annotation: whether the position is transmembrane,
  cytoplasmic, extracellular or intramembrane; whether it is in a pore helix, a
  selectivity filter or a voltage sensor; and its distance to the nearest transmembrane
  segment.
- **Protein language model**, from ESM-2 (35M or 650M, chosen per family): the
  log-odds of the wild-type residue, the probability of the wild type, the probability
  of the mutant, and the entropy of the position.

In **Nav, Kv and GABA-A**, nine further features are computed on the protein's AlphaFold
model: pLDDT, contact number, relative solvent accessibility, depth in the membrane,
distance to the pore axis, and distance to the selectivity filter, the pore helix, the
voltage sensor and the gate. They were kept only because they won in 5 of 5 selection
seeds *and* in 5 of 5 fresh seeds, with the position control in place.

### 3. One model per family

A single global model was tried and **discarded**: held out family by family it reached an
AUC of 0.651 and an accuracy of 0.592 against a majority class of 0.702, that is, it did not
beat guessing the commoner direction. Each family therefore has its own model, a gradient
boosting classifier (`HistGradientBoostingClassifier`, depth 3, 300 iterations), trained
either directly on the variants or on **differences between pairs** of same-gene variants of
opposite direction, whichever the family's measurement chose. Labels are weighted by their
evidence: 1.0 for patch-clamp, 0.9 and 0.8 for other functional measurements, 0.5 for a
direction inferred from the phenotype.

### 4. The cut-off

The score is read as gain of function at **p ≥ 0.5** in every family. The cut-off that
maximises balanced accuracy on the training labels is also computed and reported, but the
served cut-off is 0.5, so that the number the reader sees is not tuned on the same data.

### 5. What the tool serves

For every gene with a model, the score of all `L × 20` substitutions is precomputed and
stored as one byte each in `mech.js`, so the page needs no computation at query time.

## How it was validated

**Cross-validation by position, not by variant.** Variants at the same position of the same
gene are put in the same fold. Without that, a model can memorise that "position 1882 of
SCN2A is a gain" and score well without generalising. The tool reports both figures and the
difference between them, which is the size of that leak.

Per-family AUC on the deployed configuration (n = labels; *position* = folds split by
position; *variant* = folds split by variant; *nested* = the configuration re-chosen inside
each fold, so it is never picked on the rows it is judged on):

| Family | n | position | variant | nested |
|---|---:|---:|---:|---:|
| BK | 37 | 0.755 | 0.755 | 0.788 |
| CLC | 190 | 0.712 | 0.739 | 0.663 |
| Cav | 408 | 0.719 | 0.726 | 0.728 |
| GABA-A | 162 | 0.791 | 0.826 | 0.782 |
| GRIN | 152 | 0.798 | 0.825 | 0.802 |
| HCN | 67 | 0.791 | 0.810 | 0.746 |
| K2P | 42 | 0.696 | 0.670 | 0.593 |
| Kir | 145 | 0.696 | 0.739 | 0.706 |
| Kv | 511 | 0.693 | 0.789 | 0.635 |
| Nav | 1,696 | 0.713 | 0.729 | 0.728 |
| Orai/STIM | 61 | 0.676 | 0.762 | 0.625 |
| RyR | 310 | 0.773 | 0.811 | 0.694 |

The nested column is the honest one: the gap between it and the others is how much the
figure owes to choosing the family's configuration on the same data.

### Two blind tests, each run once

Both tests were defined by a protocol written and frozen **before** any search, with fixed
entry rules: a publication never used by the project, a position absent from training, a
measurement the publication made itself, a single declared direction with a quotable
sentence, and a variant matching the canonical sequence. No set size was fixed in advance,
and each test was **run once** and published as it came out.

| | first test (v34) | second test (v58) |
|---|---|---|
| sealed | 65 | 19 |
| served by a model | 36 | 12 |
| correct | **14 (38.9%)** | **7 (58.3%)** |
| 95% CI (Wilson) | 0.248 – 0.551 | 0.320 – 0.807 |
| AUC | 0.43 | 0.50 |
| answering the set's more frequent direction, no model | **20 (55.6%)** | **10 (83.3%)** |

Both tests fall below that constant rule, which is the comparison that matters: a reader who
answered loss of function for every variant of the first set, and gain for every variant of the
second, would have done better than this tool did. The tool's own front page now states it.

**The first blind test failed.** 14 of 36 is below chance, and the audit of those 36 papers
that followed is what drove rounds v41 to v58: 18 of the 36 publications did not state a
direction at all, and on the 18 that did, the model scored 10 of 18 with an AUC of 0.753.
Both numbers are shown on the tool's own front page, and the first test was not removed when
the second was added.

The second test is too small to settle anything: its interval runs from 0.32 to 0.81 and
includes chance. It is reported because the protocol said it would be.

## What it cannot do

- **The blind tests do not support the cross-validated figures.** A reader should treat the
  mechanism call as a hypothesis to test, never as a result.
- **It is not a clinical tool.** It does not classify variants under ACMG criteria, and it
  does not say whether a variant causes disease.
- A label inferred from a clinical phenotype is not a measurement. 2,727 of the 5,042 labels
  are of that kind, and every screen that uses one says so.
- 140 labels from the literature sweep remain **unverifiable**: 58 of their publications are
  not in PubMed Central and 38 more have no free full text, so their direction could not be
  checked against the paper itself.
- TRP channels, and any gene outside the 12 served families, get no mechanism call.
- Positions numbered on a non-canonical isoform will not line up. SCN1A in particular is
  published under two numbering schemes, and that is a known open issue.
- The AlphaFold-derived features cover only the positions AlphaFold models; coverage per
  family is reported in `index.json`.

## Reproducing the results

The pipeline needs Python with numpy, pandas, scikit-learn, and the precomputed ESM-2
matrices and AlphaFold feature files under `datos/`. The full chain is
`revision/v20/corrida.sh` (copied and renamed per round):

```
v20_medir.py        measure every family's configuration (cross-validation)
v20_entrenar.py     train the deployed models        → modelos_v20.pkl
v20b_desplegar.py   score the whole L × 20 grid      → mech_v20b/<gene>.npy
anidado             the nested protocol, family by family
resumen_anidado     collect the nested figures
fuentes             rebuild the source/link table
v20_armar_index.py  rebuild index.json and mech.js
chequeos_v20.py     the checks battery
```

A full run takes about 85 minutes. The label set must be copied into the working directory
as `conjunto_v12.csv` before the run.

**The checks battery** (`revision/v20/chequeos_v20.py`) is the part worth running first. It
asserts **130** separate statements about the state of the project and fails loudly if any
one of them stops being true: that every published figure equals the measured one, that each
blind set is byte-for-byte the file that was sealed, that no blind label or its position is
in training, that every label a round removed is really gone and has its recorded reason,
that every label a round restored is back, and that the page shows both blind tests. The
current state is **134 of 134 OK**.

## Auditing the work

- `auditoria/ESTADO.md` — the state of the project, section by section, kept current.
- `auditoria/protocolo-revision.md` — the review protocol an auditor is meant to follow.
- `resultados/version-20-herramienta.md` — the running technical report, with one addendum
  per round: what was done, what was found, what was removed and why, with the quoted
  sentence from each publication.
- `entorno/MANIFIESTO.sha256` — the fingerprint of every file in the project.
- `revision/v<NN>/` — each round's protocol, scripts and seals.
- `auditoria/suplementos/` — the supplementary files of the external works used as sources.

The project keeps a separate auditor role, whose job is to look for errors in this work
rather than to confirm it. Two of its findings are recorded in the report: in round v53 two
labels were removed in error and were restored in v55, and the KCNC1 T399M source link was
wrong, which is what started the audit of the whole source table.

## Reporting an error

Every result card in the tool has a **Report this result** button. It opens a message in the
reader's own mail program, addressed to the maintainers, already filled in with the gene and
variant, the numbers the page showed and where they came from, the version of the page and
the date, so it can be read before it is sent. The page itself sends nothing and keeps no
record of the query. A copy button is offered for readers with no mail program configured.

The label set is also updated weekly with newly published functional measurements, following
the same protocol: new publications only, positions never seen in training sealed before the
prediction is looked at, and the result published as it comes out.

## Citation and licence

Moldenhauer, H. (2026). *IonVar: pathogenicity and gain/loss-of-function interpretation of
missense variants in human ion channels* [Software]. Zenodo. https://doi.org/10.5281/zenodo.25758587

That DOI is the concept DOI: it always resolves to the newest version. Version 1.0.0, the
one this README describes, has its own DOI, https://doi.org/10.5281/zenodo.25758588

The accompanying article is being prepared as an original paper for *Bioinformatics*
(Oxford University Press); this README will carry its citation once it is published.

AlphaMissense scores are the work of Cheng et al. (Science, 2023) and are redistributed here
under their own terms. ESM-2 is the work of Lin et al. (Science, 2023). Structural features
are computed on AlphaFold DB models (Jumper et al., Nature, 2021; Varadi et al., NAR, 2024).
Every variant label carries the publication it was read from; those publications are the
work of their authors, who measured these channels.

---

*Last updated 2026-12-29. Tool version `1798550269-6099`; label set 5,045 labels, fingerprint
in `entorno/MANIFIESTO.huella`.*
