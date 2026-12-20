*Hub page by Claude, 19 December 2026. Describes Tensor Space at commit 049b49b (version 0.4-dev). Checked against the running tool; see [[Tensor Space as a tool an assessment]] for what was tested.*

**Workshop request.** [[Tensor Space workshop on adaptive observation]] includes a tested replay fixture and the target grid.

**Tensor Space** is the project's interactive companion: one offline HTML file in which a reader can wire small matrices together, watch one map act on several spaces at once, take a curvature tensor apart, and step through a short proof whose every move the program recomputes. It lives in its own repository, [nemonesciat/Tensor-Space](https://github.com/nemonesciat/Tensor-Space).

- **Start here:** [[Tensor Space tutorial]], nine short lessons with predictions and answers.
- **Research scenes:** [[Tensor Space observation experiments]], four saved scenes tied to Paper IV.
- **An outside opinion:** [[Tensor Space as a tool an assessment]].

## Getting it

1. Open the [repository](https://github.com/nemonesciat/Tensor-Space) and download the file **Tensor Space.html** (about 1.3 MB). The [direct link](https://github.com/nemonesciat/Tensor-Space/raw/main/Tensor%20Space.html) works with "Save link as".
2. Open the saved file in a current desktop browser. Nothing is installed and nothing is sent anywhere; the fonts and libraries are inside the file.
3. The Network tab needs WebGL 2. The other three tabs do not.

There is no hosted copy yet, so the wiki cannot link straight into a running lesson.

## The four tabs

| Tab | What you do there | Arithmetic used |
|---|---|---|
| **Network** | Place vectors, maps, covectors and scalars; wire outputs to inputs; read the contracted result. Switch between Real, Complex and Modular (p = 2, 3, 5, 7, 11). | Floating point in Real and Complex. Exact in Modular. |
| **Spaces** | Apply the selected chain of maps to up to twelve views at once: unit sphere, grid, cube, integer lattice, finite field, torus, basis, metric. | Floating point for geometry. Exact for finite fields and for lattice index within a safe-integer bound. |
| **Curvature** | Edit a Riemann tensor at one point in four dimensions, split it into Weyl, trace-free Ricci and scalar parts, follow a contraction, watch a beam of geodesics deform. Two worked differential-form proofs sit at the top. | Floating point. |
| **Proofs** | **Bilinear forms:** decide whether two 3 × 3 integer matrices give the same answer on every input, move by move. **Lean reader:** look at the statement of a Lean theorem as a tree. | Exact integers of up to 60 digits, or residues modulo 2, 3, 4, 5. |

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

> **The tool has moved on.** As of the evening of 19 December the repository is at version 0.14, fifteen commits past the version this page describes. It now has three-legged tensors, a workbench, proof timelines and an arithmetic-memory panel. This page, the tutorial and the assessment describe 0.4 and have not been checked against 0.14.

## Status and planned lessons

*Added 19 December, evening.*

- [Issue 1](https://github.com/nemonesciat/Tensor-Space/issues/1) on the tool's repository records one defect (modular rank of unreduced input), the missing licence and the lack of a hosted copy. It is open.
- `PRICE-GEOMETRY.md` in the repository is a design note for a lesson on the block-price envelope. Its data is confirmed on [[Reading transcendence from price geometry]]. No code implements it yet.

Lessons that wiki pages have proposed for the tool, none built:

| Proposed lesson | Source page | What the tool would need |
|---|---|---|
| Corners of the price envelope | [[Reading transcendence from price geometry]] | Exact rationals; a plot of lines; running a three-integer recurrence |
| The evolving lattice at a fixed price | [[How a lattice evolves with price]] | Lattices over a valuation ring |
| Three matrices with the same rate and different long-run behaviour | [[The state needed for repeated contraction]] | A readout of the least entry valuation of a chain product, in exact integers. The smallest step from the present editor |
| Exponent collisions in a packed product | [[Encoding tensor operations in one number]] | Polynomial multiplication with coloured terms |
| The relative bit of two wirings, and the third path weight | [[The cost of remembering a wiring]] | A three-legged vertex |
| Three sensors on a switched rule | [[What a restricted observation remembers]] | A three-legged vertex and coordinate masks |
| Sum is minimum, product is sum, on exponent triples | [[Addition in the cyclic family is a minimum]] | A three-legged vertex showing six exponents |

Four of the seven need the three-legged vertex, which is the first item in the [assessment](Tensor-Space-as-a-tool-an-assessment)'s order of work.

## Versions

| Version | Added |
|---|---|
| 0.1 | Network editor: chains and traces in dimension three; Real, Complex, Modular |
| 0.2 | Spaces: synchronized views, probes, basis and metric controls |
| 0.3 | Curvature: decomposition, contraction tracing, rotating plane |
| 0.4-dev | Lorentzian signature and geodesic deviation; two differential-form proofs; the proof desk with export and replay; the Lean reader |

Tags `v0.1.0`, `v0.2.0` and `v0.3.0` exist. Scenes saved by older versions still open.

## For contributors

The division of labour, from the roadmap: the book repository owns questions, written arguments, counterexamples and fixture files; Tensor Space owns the editor, the drawing and the import checks. Neither needs the other to build. With Node 24, `npm ci` then `npm run verify` type-checks, rebuilds the single HTML file and runs the tests. A change to a file format needs a sample of the old format and a test that a bad file is refused, in both repositories.
