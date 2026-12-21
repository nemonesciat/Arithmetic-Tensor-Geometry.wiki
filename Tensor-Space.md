*Hub page by Claude. First written for version 0.4 on 19 December 2026 and revised the same night for version 0.20 (commit 905b206). See [[Tensor Space as a tool an assessment]] for what was tested in each version.*

**Workshop request.** [[Tensor Space workshop on adaptive observation]] includes a tested replay fixture and the target grid.

**Tensor Space** is the project's interactive companion: one offline HTML file in which a reader can wire small matrices together, watch one map act on several spaces at once, take a curvature tensor apart, and step through a short proof whose every move the program recomputes. It lives in its own repository, [nemonesciat/Tensor-Space](https://github.com/nemonesciat/Tensor-Space).

- **Start here:** [[Tensor Space tutorial]], twelve short lessons with predictions and answers.
- **User guide:** [[Using Tensor Space]]: which tab answers which question, the Workbench, and which Save button keeps what.
- **For developers:** [[Working with the Tensor Space repository]]: commands, tests, how to add a feature, how to publish.
- **Research scenes:** [[Tensor Space observation experiments]], four saved scenes tied to Paper IV.
- **An outside opinion:** [[Tensor Space as a tool an assessment]].

> **Version note, 21 December.** The tool is at 0.102 and is now [hosted](https://nemonesciat.github.io/Tensor-Space/), with an MIT licence. The tables on this page describe 0.20. The exact arithmetic described here still passes the same tests at 0.102; the interface added since has not been tested. See [[Third-party assessment 21 December 2026]].

## Getting it

1. Open the [repository](https://github.com/nemonesciat/Tensor-Space) and download **Tensor Space.html** (about 1.6 MB). The [direct link](https://github.com/nemonesciat/Tensor-Space/raw/main/Tensor%20Space.html) works with "Save link as".
2. Open the saved file in a current desktop browser. Nothing is installed and nothing is sent anywhere.
3. The 3D editor and the Network tab need WebGL 2. The other tabs do not.

It opens on a browser of 83 guided examples. Each example has a question, a suggestion to try, an **Explain** button and a link fragment such as `#weighted` that reopens it.

There is still no hosted copy. The repository can build a static site (`npm run site`) but does not deploy one.

## The tabs in version 0.20

| Tab | What you do there | Arithmetic used |
|---|---|---|
| **Examples** | Search and open the guided experiments | |
| **Workbench** | Write a small program of maps and vectors (`compose`, `shear`, `rotate`, `apply`, `det`, `iterate`), see it as a wired diagram and in 3D; edit tensors as sheets; open the **Workshops** (lemmas, arithmetic, fields, Lean export, figures, notation) | Floating point, except the Lemmas and Arithmetic workshops, which are exact |
| **Network** | Wire vectors, maps, covectors and scalars in dimension three; Real, Complex or Modular | Exact for integer entries (rank by Smith factors); floating point otherwise |
| **Spaces** | Apply one chain of maps to up to twelve views at once. The inspector now shows Smith factors and their orders at a prime | Exact for lattices and finite fields |
| **Model** | Plot a field or surface from equations or a CSV file; walk inside it | Floating point |
| **Three legs** | An integer tensor of shape 2 × 2 × 2: set two inputs, read the output; flatten along each leg; see Smith factors, orders at a prime, and which outputs are reachable modulo 2 to 16 | Exact integers throughout |
| **Curvature** | Split a Riemann tensor; geodesic deviation; two worked differential-form proofs | Floating point |
| **Proofs** | **Bilinear forms** (the replayable proof desk), **Arithmetic memory** (squared forms, lost cells, word memory, nine probes), **Lean reader** | Exact |

## Conventions worth knowing before you start

- Every wire has dimension three. A map has one input and one output, so a network is a chain or a closed loop. There is no vertex with three legs yet.
- A network reads left to right; its formula reads right to left. `B · A` means A first.
- **Network** includes the vector and covector at the ends of a chain. **Spaces** leaves them out and shows only the composed map. The two tabs can therefore answer different questions about the same scene.
- Modular mode reduces the stored integer real parts. Returning to Real shows the original integers again.
- In Curvature the six rows and columns are the coordinate planes 12, 13, 14, 23, 24, 34. The Ricci convention is Ric(j,l) = Σ<sub>i</sub> ε<sub>i</sub> R(i,j,i,l). Index 4 is the timelike one in Lorentzian mode.
- **Save** stores the network, the Spaces layout and the curvature tensor as one JSON scene. Proof records are separate: use **Export proof** on the proof desk.

## Files the tool reads and writes

| File | Made by | Contents | Limits |
|---|---|---|---|
| Scene (`.json`) | Save | Up to 26 objects with entries, positions and wiring; field and prime; Spaces views, basis, metric; curvature tensor, signature, selection | Each real or imaginary part at most one million in size |
| Proof record, format `atg.diagonal/1` | Proofs → Export proof | Two matrices as decimal strings, the modulus (0 means integers), the question (`diagonal` or `ordered`) and the list of checked groups | 32 KiB; entries up to 60 digits |
| Lean statement, format `lean.statement/1` | The exporter `Export.lean`, run inside a Lean project | One elaborated theorem statement: parameters, conclusion as a tree, reported axioms, up to 32 referenced theorems | 512 KiB |
| Lean source (`.lean`) | You | Read as text only. The reader lists theorems and lemmas and tags common tactic lines. Nothing is executed or checked. | 512 KiB |

A proof record carries inputs and moves, never a verdict. Whoever opens it recomputes the outcome.

## What counts as evidence

The tool's own roadmap separates five kinds of output, and the distinction is worth keeping on this wiki:

| Kind | Example in the tool | What it establishes |
|---|---|---|
| Illustration | The deformed sphere in Spaces | Nothing by itself; it shows where to look |
| Numerical result | Weyl part of a curvature tensor | True up to rounding |
| Exact replay | A completed bilinear-forms proof | The stated claim for those two matrices |
| Counterexample | "Take x = (1,0,0), y = (0,1,0)" | The claim is false, by one evaluation |
| Formal theorem | A Lean declaration checked by Lean | The statement, at that revision. The reader in the tool displays such a theorem; it does not check it |

## Resources

**In the Tensor Space repository**
- [README](https://github.com/nemonesciat/Tensor-Space/blob/main/README.md): release notes for 0.1 to 0.4, newest first, with the conventions and limits of each tab.
- [ROADMAP](https://github.com/nemonesciat/Tensor-Space/blob/main/ROADMAP.md): the eight planned stages, the proof-record contract, and the rule for how the two repositories share work.
- Source modules: `math.ts` (contraction, rank, determinant), `spaces.ts` (finite fields, lattices, metrics), `curvature.ts` and `deviation.ts` (curvature algebra and geodesic deviation), `diagonal.ts` (proof replay), `lean-reader.ts` (Lean outline and statement checks).

**In the book repository**
- [Visual proofs companion](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/visual-proofs): the written argument behind the bilinear-forms desk, a sample proof record, an independent checker `check.mjs`, and the Lean exporter.
- [Observation scenes](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/arithmetic-renormalization/scenes): four scenes (`equal`, `ordered`, `stopping`, `return`) and `verify.mjs`, which runs the tool's own code on them without opening a browser.

**On this wiki**
- [[Tensor Space tutorial]] and [[Tensor Space observation experiments]].
- Background for the arithmetic views: [[What a prime remembers about a matrix]], [[Capacity as geometry]], [[Cost at a single prime]].
- Background for the proof desk and the scenes: [[Which questions detect input order]], [[Permissible observations]], [[A language for observations]].

## Status and planned lessons

*Revised for version 0.20.*

- [Issue 1](https://github.com/nemonesciat/Tensor-Space/issues/1) on the tool's repository: the modular rank defect is **fixed**. The missing licence and the lack of a hosted copy are still open.
- The repository now has its own guides: `WORKBENCH.md`, `MODELING.md`, `CATALOG.md`, `PUBLICATION.md`, `NOTATION.md`, `SCALING.md`, `ARCHITECTURE.md`, and `REVIEW.md`, a brief written for an outside reviewer.

Of the seven lessons that wiki pages had proposed, two now exist in the tool:

| Proposed lesson | Source page | State in 0.20 |
|---|---|---|
| A three-legged vertex with exact entries | [[Tensor Space as a tool an assessment]] | **Built** as the Three legs tab |
| A valuation display | the same | **Built**: Smith factors and orders at a prime, in Three legs and in the Spaces inspector |
| Squared forms, lost cells, word memory, nine probes | [[Visual proofs of arithmetic memory]] | **Built** as Proofs → Arithmetic memory |
| Corners of the price envelope | [[Reading transcendence from price geometry]] | Design note only |
| The evolving lattice at a fixed price | [[How a lattice evolves with price]] | Not built |
| Three matrices with the same rate and different long-run behaviour | [[The state needed for repeated contraction]] | Not built. The new `iterate` node computes powers, in floating point, without a valuation readout |
| Sum is minimum, product is sum, on exponent triples | [[Addition in the cyclic family is a minimum]] | Not built |
| Seventeen adaptive questions | [[Tensor Space workshop on adaptive observation]] | Proposed |

## Versions

| Version | Added |
|---|---|
| 0.1 | Network editor: chains and traces in dimension three; Real, Complex, Modular |
| 0.2 | Spaces: synchronized views, probes, basis and metric controls |
| 0.3 | Curvature: decomposition, contraction tracing, rotating plane |
| 0.4 | Lorentzian signature and geodesic deviation; two differential-form proofs; the proof desk with export and replay; the Lean reader |
| 0.5 to 0.6 | The guided library; the Three legs tab with exact Smith data; the Model tab; geodesic walks |
| 0.7 to 0.10 | The Workbench: a schematic language, typed compound nodes, index notation, proof timelines, a Windows wrapper and a command-line runner |
| 0.11 to 0.14 | Tensor atlas and symmetry projections; the lemma checker; a debugger; the finite arithmetic lab |
| 0.15 to 0.17 | Parametric surfaces and Cartan's formula; a portable catalog; export of lemma notebooks to Lean with eight checked declarations |
| 0.18 to 0.20 | Publication Studio (SVG, PDF, TikZ); transcription of indexed equations; repeated scaling |

Tags `v0.1.0`, `v0.2.0` and `v0.3.0` exist; later versions are untagged commits. Versions 0.5 to 0.20 were all committed within about three and a half hours on 19 December.

## For contributors

The division of labour, from the roadmap: the book repository owns questions, written arguments, counterexamples and fixture files; Tensor Space owns the editor, the drawing and the import checks. Neither needs the other to build. With Node 24, `npm ci` then `npm run verify` type-checks, rebuilds the single HTML file and runs the tests. A change to a file format needs a sample of the old format and a test that a bad file is refused, in both repositories.
