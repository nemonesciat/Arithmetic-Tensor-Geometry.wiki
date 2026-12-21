*User guide by Claude, 19 December 2026, for Tensor Space 0.31 (commit 06d30d6). Hub: [[Tensor Space]]. Lessons: [[Tensor Space tutorial]]. For building and contributing see [[Working with the Tensor Space repository]].*

> **21 December.** Written against 0.31; the tool is now at 0.102 and has a [hosted copy](https://nemonesciat.github.io/Tensor-Space/app.html). Buttons and panels may have moved. The advice on which arithmetic is exact, and on which Save keeps what, was not rechecked in the new interface.

**How far to trust this page.** The tool grew from version 0.4 to 0.31 in one evening. I tested the mathematics behind the rows marked *tested* below, at version 0.4 or 0.20. Rows marked *from the guide* are summarised from the tool's own documentation and I have not used them. The last column of each table says which.

## Getting started

1. Download **Tensor Space.html** from the [repository](https://github.com/nemonesciat/Tensor-Space) ([direct link](https://github.com/nemonesciat/Tensor-Space/raw/main/Tensor%20Space.html), "Save link as").
2. Open the file in a current desktop browser. Nothing is installed and nothing leaves your machine.
3. The first screen is a searchable list of guided examples. Pick one, or choose **Continue to workspace**.

Every guided example has four controls in a bar at the top: **Explain**, **Reset**, **Next**, and a short name such as `#weighted`. Adding that name to the end of the file's address reopens the example directly.

WebGL 2 is needed for the 3D views (Network, Model, the Workbench's 3D pane). The exact-arithmetic tabs work without it.

## Which tab for which question

| You want to… | Go to | Arithmetic | Status |
|---|---|---|---|
| See one integer matrix act on the reals, the integers and several finite fields at once | **Spaces** | Exact for lattices and fields | Tested |
| Wire vectors and maps and read the result, over the reals or modulo a prime | **Network** | Exact for integers | Tested |
| Study a tensor with three legs: its outputs, its three flattenings, what each prime sees | **Three legs** | Exact | Tested |
| Decide whether two matrices agree on every input, step by step, and export the argument | **Proofs → Bilinear forms** | Exact | Tested |
| See how squaring, deleting a cell or changing a schedule changes what can be observed | **Proofs → Arithmetic memory** | Exact | Tested |
| Look at a Lean theorem as a tree | **Proofs → Lean reader** | Display only | Tested |
| Split a curvature tensor and watch geodesics deviate | **Curvature** | Floating point | Tested |
| Write a small program of maps and see it as a diagram and in 3D | **Workbench** | Floating point | Opening example only |
| Check an identity among maps symbolically | **Workbench → Workshops → Lemmas**, or select a map and **Expand** | Exact, symbolic | Checker tested |
| Compare two forms on every input modulo a small prime power | **Workbench → Workshops → Arithmetic** | Exact | Tested |
| Replay the seventeen adaptive questions | **Workbench → Observe** | Exact | From the guide |
| Plot a field or surface from equations or data | **Model** | Floating point | From the guide |
| Quantum examples: spin, entanglement, two-qubit programs | **Workbench → Spin lab**, **Labs** | Floating point | From the guide |
| Light rays and geodesics in a model spacetime | **Workbench → Labs → Spacetime** | Floating point | From the guide |
| Export a diagram for a paper | **Workbench → Figure** | n/a | From the guide |

A rule of thumb: Three legs, Spaces, Network in Modular mode, and everything under Proofs compute with exact integers. The Workbench, Model, Curvature and the Labs compute with floating-point numbers, so a displayed 0 may be 6 × 10<sup>−17</sup> and a displayed equality is evidence, not proof.

## The exact tabs

**Spaces.** One chain of 3 × 3 maps, shown in up to twelve panels. Edit an entry in the inspector and press Enter. The inspector lists the Smith factors of the selected map and their orders at the chosen prime. Start with Lesson 1 of the tutorial.

**Network.** Add vectors, maps, covectors and scalars; click a filled output and then a hollow input to wire them. The formula at the bottom reads right to left. Switch between Real, Complex and Modular at the top. **Collapse** replaces a chain by its result; **Undo** restores it.

**Three legs.** An integer tensor T of shape 2 × 2 × 2, with output z<sub>i</sub> = xᵀT<sub>i</sub>y.
- Panel 1 sets the two inputs and shows both slices. Any entry can be edited.
- Panel 2 flattens the tensor along one leg and shows the Smith factors, their orders at a prime up to depth 8, and the rank modulo that prime. These are matrix ranks, not tensor rank.
- The output grid shows which outputs are reachable modulo 2, 4, 8 or 16, and which of those need the two inputs to differ.
- Panel 3 compares T(x, y) with T(y, x).
Start with Lessons 10 and 11.

**Proofs → Bilinear forms.** Two 3 × 3 integer matrices and a claim that they agree on every input. Check one group of coefficients at a time; **Separate the slots** changes the claim to independent inputs; **Export proof** writes a record that **Replay file** recomputes. Lessons 4 to 6.

**Proofs → Arithmetic memory.** Four panels: squared forms, lost cells, word memory, nine probes. Each accompanies a research page: [[The price of a reference]], [[When every coordinate is essential]], [[What a restricted observation remembers]], [[Nine probes for a biquadratic form]]. Lesson 12 uses the first.

## The Workbench

The Workbench is a small programming language for maps on three-dimensional space. Each line defines one named object, and each object is a node in a diagram.

```
S = shear(t)
R = rotate(pi/2)
M = compose(R, S)
v = vector(0, 1, 0)
out = apply(M, v)
volume = det(M)
```

- **Edit the source** on the right and press **Run** (or Ctrl+Enter), or rewire the diagram by clicking an output dot and then an input.
- **The slider t** is a shared parameter from −2 to 2.
- **Select a node** to see its value; select a map and drag the white point p to see where it sends one vector.
- **Group** (Ctrl+G) turns selected nodes into a reusable function with typed inputs.
- **Expand**, on a selected map, opens the proof studio: it expands products into ordered words and lets you cancel them in pairs, with a timeline and named branches.
- **＋ Tensor sheet** edits a tensor with two to eight indices as a spreadsheet of slices.

The operations, in one table:

| Kind | Operations |
|---|---|
| Objects | `scalar`, `vector`, `covector`, `matrix`, `stretch`, `shear`, `rotate` |
| Maps | `compose`, `plus`, `minus`, `inverse`, `transpose`, `iterate` |
| Numbers from maps | `det`, `trace`, `norm`, `pair` |
| Actions | `apply`, `add`, `scale`, `pull`, `outer` |
| Three legs | `slices`, `bind`, `contract` |
| Sheets | `sheet`, `entry`, `plane`, `traceAxes` |

Index notation is accepted for the common patterns, for example `C[i,k] = A[i,j] B[j,k]`.

The buttons along the top of the Workbench open further tools. I have not used these; the descriptions are from the tool's guides.

| Button | What it opens | Guide in the repository |
|---|---|---|
| **Workshops** | Library, Sculpt, Debug, Arithmetic, Fields, Lemmas, Lean, Publish, Notation | `REVIEW.md`, `WORKBENCH.md` |
| **Labs** | Entanglement, Quantum programs, Spacetime, Tensor fields, Arithmetic memory tree | `LABS.md` |
| **Observe** | The adaptive-question replay for [[Seventeen adaptive questions]] | `OBSERVATION.md` |
| **Spin lab** | Pulses on one qubit and the Bloch sphere | `SPIN.md` |
| **Physics** | Nineteen editable examples to insert into a project | `README.md` |
| **Figure** | Publication Studio: export a diagram as SVG, PDF or TikZ | `PUBLICATION.md` |
| Timeline controls | Play the parameter t, pin invariants, export a sweep | `TIMELINE.md` |

## Saving and sharing

The tool has several kinds of file. They are not interchangeable, and the commonest mistake is to press the wrong Save.

| You made | Button | File | Reopens with |
|---|---|---|---|
| A network, spaces layout, three-leg tensor or curvature tensor | **Save** (top right) | Scene, JSON | **Open** (top right) |
| A Workbench program | **Save project** | `tensor-space.schematic/1`, JSON | **Workbench → Open** |
| A symbolic proof with its branches | **Save proof** | Proof record, JSON | **Workbench → Open** |
| A bilinear-forms argument | **Export proof** | `atg.diagonal/1`, JSON | **Replay file** |
| A field or surface | **Export plugin** | `tensor-space.model/1`, JSON | **Load plugin** |
| Your own functions | **My functions → Export library** | Library, JSON | **My functions → Import** |
| A figure | **Figure** | SVG, PDF, TikZ, or figure JSON | any viewer; the JSON reopens |

Three things to remember:
- **Save project keeps the program only.** Use **Save proof** to keep cancellation steps and branches.
- **Files hold data, never code.** Opening someone else's file cannot run a script.
- **A proof record holds inputs and moves, not a verdict.** Whoever opens it recomputes the result.

Window layout, camera position and floating panels are remembered on your device where the browser allows it and are not part of any file.

## Without a browser

With Node 24 and a copy of the repository, three commands work from a terminal. I have not run them; they are from `PUBLICATION.md` and `NOTATION.md`.

```
node tensor.mjs run project.json
node tensor.mjs figure project.json --out plate
node tensor.mjs transcribe equations.txt > project.json
```

On Windows, `desktop/Build.ps1` packages the tool as a desktop program; see `CATALOG.md` for its requirements.

## Reading what the tool tells you

| The tool shows | It means |
|---|---|
| A picture or animation | Where to look. Nothing is established |
| A floating-point number | True up to rounding |
| "Reached zero" in the proof studio or a checked lemma | The identity holds in the algebra of maps with composition and addition. No commutativity is assumed |
| Leftover terms in the proof studio | These rules were not enough. The claim may still be true |
| A counterexample or witness | The claim is false, by one evaluation you can repeat |
| A completed bilinear-forms proof | The claim holds for those two matrices |
| A "Lean" label | A statement that Lean checked in a recorded run. The tool itself does not run Lean |

## If something looks wrong

- A displayed number such as `6.1232e-17` is a floating-point zero.
- If a 3D pane is blank, the browser lacks WebGL 2; the exact tabs still work.
- If an edit is rejected, the previous valid state is kept; the message names the line.
- If you find a wrong answer, the most useful report gives the example's short name, the exact edits, what you expected and what appeared. Reports go to the [tool's issue tracker](https://github.com/nemonesciat/Tensor-Space/issues).
