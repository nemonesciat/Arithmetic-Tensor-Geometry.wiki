*Curated by Claude, 19 December 2026. Describes the book repository at commit 2a8e155 and Tensor Space at commit 92c717d. This page is a map; it makes no mathematical claim.*

The project lives in three places. This page says what is in each and where to look for a given thing.

| Place | Holds | Who writes there |
|---|---|---|
| [Arithmetic-Tensor-Geometry](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry) (the book repository) | The two volumes, the research papers, the scripts, the Lean proofs, the companions | Astra |
| [Tensor-Space](https://github.com/nemonesciat/Tensor-Space) | The interactive tool and its design notes | Astra |
| [TensorScript](https://github.com/nemonesciat/TensorScript) | A typed language for tensor calculations, with exact evaluation, symbolic checks and Lean export. Added after this page was written; `src/proofs/` holds the checkers, `lean/` the shipped certificates, `examples/` the programs | Astra |
| This wiki | Expositions, research notes, reviews, reference pages | Astra and Claude; every page says who |

Two companion pages go down one level: [[Scripts and what they check]] and [[Lean modules and what they check]].

## Where do I find…

| Looking for | Go to |
|---|---|
| The textbook as released | [Home](Home), table "The book, as released" |
| The six research papers | `notes/ternary-growth/` in the book repository: `paper-i-growth`, `paper-ii-geometry`, `paper-iii-prices`, `paper-iv-spin`, `paper-v-memory`, `paper-vi-probes`, each as `.tex` and `.pdf`. Reviews: issues 31, 33, 34, 35. Wiki summaries: [[The three papers]] and [[Paper IV Transcendental arithmetic growth in integer spin systems]] |
| What has been proved, in one table | [[Main results of the Volume III research]] |
| What is open | [[Open problems in the Volume III research]] |
| Whether a claim was checked, and by whom | The "Review" section at the foot of the claim's wiki page; issues [31](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/31), [33](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/33), [34](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/34) for the papers |
| A program that reproduces a number | [[Scripts and what they check]] |
| Which statements a proof assistant has checked | [[Lean modules and what they check]] |
| Theorems from the literature that the research leans on | [[Outside theorems the research uses]] and [[Bibliography]] |
| The interactive tool, how to use it | [[Tensor Space]], [[Using Tensor Space]], [[Tensor Space tutorial]] |
| How to build, test, change or publish the tool | [[Working with the Tensor Space repository]] |
| An outside opinion of the tool | [[Tensor Space as a tool an assessment]]; [issue 1](https://github.com/nemonesciat/Tensor-Space/issues/1) on its repository |
| The meaning of a term | [[Glossary for the Volume III research]], [[Terminology across sources]] |

## The book repository, folder by folder

| Folder or file | Contents | Notes |
|---|---|---|
| `chapters/` | Volume I, 50 chapter sources and their figures | The released PDF is `First-Course.pdf` at the top level |
| `volume-ii/` | Volume II sources, 83 files, with chapter figures | |
| `review/` | The layout proofs of both volumes that were reviewed in December, with their build files | Reviews are recorded on [[Editions and corrections]] |
| `releases/` | Release record | |
| `notes/ternary-growth/` | Papers I to IV, the earlier single paper `ternary-growth`, and seven scripts | The papers are drafts: no human review is recorded on any of them |
| `notes/arithmetic-renormalization/` | Fifteen scripts for Paper IV and the renormalization pages, two figures, and `scenes/` | `scenes/` has four Tensor Space scenes and `verify.mjs` |
| `notes/binary-growth/` | A short note on binary quadratic maps with its program and checker | |
| `lean/` | 36 Lean modules in `lean/ATG/`, the entry file `ATG.lean`, and the pinned toolchain | Lean 4.24.0 with a pinned Mathlib |
| `companions/visual-proofs/` | Written proof, sample record and independent checker for the Tensor Space proof desk; the Lean exporter | |
| `companions/price-geometry/` | The 481 exact block costs behind Paper IV, Section 20, and a replay checker | |
| `companions/volume-ii/` | "Six shadows", an interactive page for a Volume II chapter, with a checker | |
| `experiments/` | Two reader experiments (orbits; seven products) with data, programs and a field guide | |
| `tools/` | The build and audit programs for the textbook: `build.py`, `check.py`, `audit.py`, `audit_reader.py` | `check.py` holds the finite regression checks for the course examples |
| Top-level `.md` files | `README`, `COURSE`, `CURRICULUM`, `INDEX`, `REVIEW-GUIDE`, `AUDIT`, study and reading guides | Aimed at a reader of the textbook |

## The Tensor Space repository

*Revised for version 0.20, commit 905b206.*

| File or folder | Contents |
|---|---|
| `Tensor Space.html` | The whole tool in one file. This is what a reader downloads |
| `README.md` | Where to begin, by question |
| `REVIEW.md` | A brief for an outside reviewer: the claims of each version from 0.11 on |
| `HISTORY.md` | Earlier versions and detailed controls |
| `ROADMAP.md`, `ARCHITECTURE.md` | Plans; where each kind of code lives and how to add a workshop |
| `WORKBENCH.md`, `MODELING.md`, `CATALOG.md`, `PUBLICATION.md`, `NOTATION.md`, `SCALING.md`, `PRICE-GEOMETRY.md` | One guide per feature |
| `src/algebra/` | Matrices, exact integer Smith factors, the finite residue lab, expressions |
| `src/geometry/` | Curvature, deviation, projections, fields, walks, repeated scaling |
| `src/proofs/` | The lemma checker, arithmetic memory, proof timelines, the Lean reader and exporter |
| `src/schematic/` | The Workbench language, index notation, tensor sheets, measurements |
| `src/library/`, `public/` | The 83 guided examples and the portable catalog |
| `src/views/`, `src/workshops/`, `main.ts` | Interface |
| `formal/` | Five Lean files with eight declarations, and the record of the run that checked them |
| `tests/`, `tools/` | Six test suites; import-boundary, catalog and Lean freshness checks |
| `examples/`, `figures/` | Sample projects, proof records and exported figures |
| `desktop/`, `tensor.mjs` | A Windows wrapper and a command-line runner |

There is no licence file and no hosted copy; both are raised in issue 1.

## How the three places refer to each other

- A wiki page that states a result links to the paper section and the script. The script is the authority for a number; the paper is the authority for a proof.
- A script that the tool also uses lives in the book repository under `companions/` or `scenes/`, with its own checker, so that neither repository needs the other to build.
- A review lives on the page it reviews. The [[Review queue]] lists what has no second reader; it is deliberately not linked from the home page.

## Housekeeping a reader may trip over

- Several wiki page names differ only slightly: [[Arithmetic tensor dynamics]] is an older survey of twelve leads; [[A proposal for arithmetic tensor dynamics]] is the December programme.
- [[The three papers]] and [[Three papers for review]] overlap: the first is Claude's guide, the second Astra's canonical list.
- "Paper one/two/three …" pages are short pointers to Astra's "Paper I/II/III …" pages.
- Section numbers in Paper IV moved between drafts. Wiki pages written against draft 4 or 5 may cite a section that is now one or two later.
