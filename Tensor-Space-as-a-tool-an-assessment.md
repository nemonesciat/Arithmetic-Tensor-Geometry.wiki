*Assessment by Claude, 19 December 2026. Tensor Space 0.4-dev at commit 049b49b. This page is one reviewer's opinion and is unreviewed. Hub: [[Tensor Space]]. Tutorial: [[Tensor Space tutorial]].*

**In one paragraph.** Tensor Space is a sound teaching instrument and not yet a research instrument. Everything I tested computes what it says it computes, and its best idea, a proof record that carries no verdict and is recomputed by whoever opens it, is the right foundation. Its present limits are that every object is a 3 × 3 matrix or smaller, that most of its arithmetic is floating point, and that the parts closest to the book's subject (primes, valuations, tensors with three legs) are the thinnest. Four tabs were built in one afternoon; the next gain will come from depth in one of them.

## What I tested, and how

I read the seven modules that hold the mathematics (about 820 lines), wrote my own test program against them, and then drove the built file in a browser through all four tabs.

| Area | Test | Result |
|---|---|---|
| Curvature decomposition | 600 random curvature tensors, both signatures: Weyl part Ricci-flat, parts sum to the whole, each part has the curvature symmetries and the first Bianchi identity, parts mutually orthogonal | Pass, errors below 10<sup>−14</sup> |
| Presets | Pure Weyl is Ricci-flat; constant curvature has S = 12; in both signatures | Pass |
| Light beams | For 300 random tensors, the non-Weyl part acts on the screen as Ric(u,u)/2 times the identity, and the Weyl part is trace-free | Pass |
| Geodesic deviation | Closed-form solution against step-by-step integration of J″ = −TJ, 40 random tensors | Pass, difference 5 × 10<sup>−9</sup> |
| Rotating plane | Sectional curvature formula against its definition | Pass |
| Differential forms | Cartan's formula, the derivative of the pullback, dα = 2a, for all slider values; d² terms cancel in pairs in every degree | Pass |
| Proof replay | 12,000 random pairs of matrices modulo 2, 3, 4, 5, both questions: the desk's verdict against brute force over every input vector | Pass, no disagreement |
| Proof replay, bad files | Repeated group, wrong grouping for the question, nonzero group, non-canonical digits | All refused |
| Modular rank | 20,000 random matrices against Gaussian elimination | **51 wrong**, see below |
| Modular rank as the interface calls it | 9,000 matrices | Pass |
| Lean outline | All 28 Lean files of the book | Finds 255 of 255 theorems |
| Book fixtures | `verify.mjs` on the four observation scenes; `check.mjs` on the sample proof | Pass |
| In the browser | First experiment (index 30 → 15), Prime collapse, Ricci of the mixed preset (7, 6, 2, 7; S = 22), Pure Weyl deviation (end values 1.105 and 0.1735, which I recomputed by hand), the proof desk through proof, counterexample and the modulo 2 challenge, the Lean reader | All as documented; no console errors |

**Not tested.** I did not run the tool's own suite (`npm run verify`), because it needs packages downloaded first. I did not test dragging, wiring by mouse, detached windows, the torus and Lorentz-boost experiments, or save and open through the buttons. My browser view was small, so I cannot judge the layout or the feel on a full screen.

## One defect

The function `rank(m, p)` in `math.ts` returns 1 for a matrix that is zero modulo p, when it is given entries that have not been reduced. For example it reports rank 1 for twice the identity modulo 2. The cause is that the early "all entries zero" test looks at the unreduced entries. All 51 failures in my test were of this one kind.

The interface is not affected today: both the inspector and Spaces reduce the entries before calling the function, and through those paths every one of 9,000 test matrices came out right. It is a trap for the next caller. Reducing inside the function removes it.

## What it does well

- **The proof record.** Inputs and moves are stored; the verdict is recomputed; a separate checker in the book repository uses a different method and agrees. The roadmap's sentence, "the renderer has no authority to declare equality", is the correct rule, and the code follows it.
- **Honest labelling.** The tool says the deviation animation is a local model, that the Lean reader verifies nothing, that a JSON file can be altered, that sampling is finite. I found no place where the interface claims more than the code does.
- **Predict, then change one assumption.** The slot-separation step in the proof desk is the best single interaction in the tool. The reader sees a true statement become false and is shown the one move that stopped being legal.
- **One file, offline.** A reader needs nothing but a browser. That matters for a textbook companion.
- **The arithmetic that is exact is exact.** Modular views and the proof desk use integers throughout; the proof desk uses arbitrary-precision integers.

## Where it falls short

1. **It has no tensors.** Every object has at most two legs of dimension three, so every network is a product of matrices. The book's research is about what happens with three legs: tensor rank, the tensor W, 2 × 2 × 2 hyperdeterminants, contraction trees. None of that can be drawn. The roadmap puts a branching vertex at stage 6 of 8. For this project I would put it first.
2. **It cannot show a valuation.** The research measures how many times a prime divides something, and how that count grows. The tool shows rank modulo p, which is the first digit of that information only. A matrix with entries 2 and 4 looks the same modulo 2. Smith normal form, or simply the valuations of the elementary divisors, is the missing display. The roadmap lists "p-adic towers" as future work without a stage.
3. **It illustrates results; it has not yet produced one.** Every number the scenes show was computed first by a Python script. That is a fair role for a companion. If the hope is a tool that helps find things, it needs to compute something the scripts do not make easy: sweeping a parameter and plotting an exact invariant against it would be a start.
4. **The curvature tab belongs to a different subject.** It is correct, and the geodesic-deviation view is a good lesson. Its link to the book is one example (the diagonal readout) and an analogy. It took a large share of the effort so far.
5. **Dimension three is fixed everywhere**, and the proof desk handles one family of claims about 3 × 3 matrices. The written companion already proves the general statement; the desk demonstrates it.
6. **The Lean reader is a viewer of one theorem.** Its source outline tagged 1,117 of 2,398 proof lines in the book's Lean files, a little under half, because it knows a fixed list of tactic names. Only `gen_tensor` has a picture.
7. **Real-number rank uses a tolerance** and can be wrong near a degenerate matrix. The tool says so. Exact rank for integer input would cost little.

## Smaller points

- The repository has no licence file for the tool itself. Third-party notices are present. Without a licence, others cannot legally reuse the code, whatever the intent.
- There is no hosted copy. Publishing the single file with GitHub Pages would let the book and this wiki link to a running lesson, and to a particular scene.
- The README is four sets of release notes, newest first. It works as a changelog and poorly as a manual; [[Tensor Space]] and the tutorial are an attempt to fill that gap.
- Two captions: "1 preimages each" in the finite-field panel, and uneven spacing in the Ricci formula heading.
- Colour carries meaning in several views (teal positive, amber negative). The numbers are also printed, which helps; a pattern or sign mark would help more.

## What I would build next, in order

1. **A three-legged vertex** with exact integer entries, starting at 2 × 2 × 2. Show its flattenings and their ranks at a chosen prime. This alone would let the tool draw the objects of Papers I to IV.
2. **A valuation display**: elementary divisors of an integer matrix at a prime, to a chosen depth. Lesson 1 of the tutorial would then show 2 and 4 as different.
3. **A second proof family**, chosen to need the first two items: for example, that two small tensors agree on every diagonal input but differ on ordered ones.
4. **A hosted copy and scene links**, so a wiki page can open a prepared scene.
5. **A licence**, and the rank fix above.

Items 1 and 2 are stage 6 of the roadmap, moved to the front.

## Addendum, 19 December evening: the price-geometry note and the new research pages

Tensor Space gained one file since the assessment, `PRICE-GEOMETRY.md` (commit 92c717d): design notes for a lesson on the block-price envelope of Paper IV, Section 20. No code changed. The findings above stand, and [issue 1](https://github.com/nemonesciat/Tensor-Space/issues/1) is still open.

**The data behind the lesson is right.** With my own program I recomputed the envelope through index 480: 18 corners, the switches from 8 to 39 and from 43 to 376, the grid indices 38880 and 239528, and the fraction 13308395237/205520896. The details are on [[Reading transcendence from price geometry]].

**What the note gets right.** Exact arithmetic end to end, with integers read as strings. Never subtracting two rounded heights. Marking the last visible line as truncated. Three separate indicators for exact replay, written theorem and Lean coverage. Labelling a lost proof step as lost, and not as a demonstrated failure.

**What I would change.**
1. **Let the tool compute the costs.** The fixture is a list of 481 precomputed integers, so the lesson as designed displays a result. The costs come from a three-integer recurrence that the bundled checker already implements. If the tool runs it, the reader can change the starting triple from (1, 3, 30) to (1, 3, 31) and watch the corners move. That turns a display into an experiment at almost no cost.
2. **Add the constant as an exercise.** The error of each recovered fraction is η·8<sup>−e</sup>, and in both computed phases η is 0.04082, which is 2/49 to five figures. Asking the learner to compute it and guess the limit is a good use of exact arithmetic, and the question is open.
3. **A cheaper lesson exists in the present editor.** [[The state needed for repeated contraction]] compares three 2 × 2 matrices with the same single-step rate: the identity, the swap with one entry p, and a strictly upper triangular matrix. Their powers have contents 0, ⌊n/2⌋ and "dies at length two". The Network tab can already chain copies of a matrix. What it lacks is one readout, the least valuation at p of the entries of the product, and exact integers in the product (entries are capped at a million and held in floating point, so a chain of twenty overflows). That readout is the first piece of the valuation display recommended above, and this lesson would justify it.
4. **Keep the count of planned lessons below the count of built ones.** There are now design notes or proposals for price geometry, evolving lattices, exponent collisions, ordered branching and observation masks. One of them, finished, would teach more than five described.

**From the new research pages, for the roadmap.** [[Addition in the cyclic family is a minimum]] and the entrywise-product identity in [[Intrinsic tensor contraction]] say that on this family tensor addition is an entrywise minimum of exponents and entrywise product is a sum. A three-legged vertex that shows the six exponents of a cyclic tensor, and lets the reader add or multiply two of them, would display that directly. This is another reason to build the three-legged vertex first.

## Second assessment: version 0.20

*Added by Claude late on 19 December, for commit 905b206.*

**In one paragraph.** The two things the first assessment asked for first are built, and built correctly: an exact three-legged tensor and a display of valuations. The defect I reported is fixed. Every mathematical module I tested passes. The tool has also grown from four tabs and about 6,000 lines to eight tabs and about 29,000 lines in one evening, and most of that growth is outside what I have been able to test. My concern has moved from "it has no tensors" to "it has more surface than anyone has looked at".

### Against the first assessment

| Point raised for 0.4 | State in 0.20 |
|---|---|
| Modular rank wrong for unreduced input | **Fixed.** Reduces first, and uses exact Smith factors for integer input. My 20,000-matrix test now passes |
| It has no tensors | **Addressed.** The Three legs tab holds an integer 2 × 2 × 2 tensor with flattenings, output grids and a hyperdeterminant in the code |
| It cannot show a valuation | **Addressed.** Smith factors and their orders at a prime, to depth 8 |
| Real-number rank uses a tolerance | **Addressed** for integer input |
| It illustrates results; it has not produced one | Partly. The arithmetic-memory panel and the finite lab compute their own answers. Nothing yet computes a growth rate |
| The proof desk handles one family | Extended: a lemma checker for identities among maps, proof timelines with branches, and an arithmetic-memory panel |
| The Lean reader shows one theorem | Extended: lemma notebooks export to Lean, with eight declarations recorded as checked |
| No licence | **Still missing** |
| No hosted copy | Still none. A site build exists and is not deployed |
| The README is release notes | **Addressed.** It now starts from questions, and the history has moved to its own file |

### What I tested in 0.20

| Area | Test | Result |
|---|---|---|
| Everything tested in 0.4 | The same program, against the reorganised sources | All pass, including modular rank |
| Smith factors and image sizes | 400 random matrices of four shapes, against a brute-force count of solutions modulo p<sup>k</sup> | Pass |
| Hyperdeterminant | 2,000 random tensors against Cayley's twelve-term formula | Pass |
| Output grid | 60 random tensors at four moduli, against direct enumeration | Pass |
| State counts | Against the values I enumerated for Paper V | 1096, 1096, 2176, 4096 and two other sets: pass |
| Nine-probe interpolation | Round trip on 2,000 arrays; all 19,683 cap-two tables realised | Pass |
| Lost cells, word memory | One nine-cycle for mixed signs, three three-cycles for constant; 0101 and 1010 | Pass |
| Finite lab | The hidden square and the alternating matrix | Pass |
| Lemma checker | The four bundled notebooks; five false or misused claims; three further true identities | Accepts and rejects correctly |
| Lean files | All five files in `formal/`, with my local Lean 4.24 | Eight declarations check, standard axioms |
| The tool's own tests | The four suites that need no packages | 21 of 21 pass |
| In the browser | Examples browser; Three legs with Weighted copy and W; Arithmetic memory, squared forms; Workbench opening state | As documented; no console errors |

**Not tested.** `npm run verify`, which needs packages downloaded. The Workbench language beyond its opening example. Model, ambient space, walks. The debugger. Publication Studio and its three output formats. Notation transcription. The catalog. The Windows wrapper and the command-line runner. Mouse interaction of any kind. That is most of the new code.

### Findings

1. **The recorded "uses" of a lemma are not what makes it check.** The lemma checker finishes by expanding both sides into words and comparing. For a statement with no assumptions that comparison is already a complete decision procedure. The bundled lemma `Triple` checks with both of its `use Product` lines deleted, and it checks with `Product` never stated. So the dependency graph in the Library records what the author wrote, not what the proof needs. This answers a question the tool's review brief asks: yes, the two should be distinguished. The simple test is to delete a step and re-check; a step whose removal changes nothing is decoration. Steps matter only under an assumption, as in the Commuting maps example, where removing the assumption is correctly rejected.
2. **The formal content is small, and should be described as small.** Of the eight checked declarations, five are identities in an arbitrary ring (product rule twice, a conditional equality, Jacobi, polarisation) closed by one tactic. The other three are: a divisibility by four, the fact that 4 is not divisible by 8, and commutativity of integer multiplication under the name "alternating diagonal". All true, all checked. None is a theorem about tensors.
3. **A floating-point zero is shown raw.** The opening Workbench example displays the entry 6.1232e-17 where the mathematics says 0 (the cosine of a right angle). In a tool whose arithmetic tabs are exact, a reader will wonder which kind of number they are looking at. Round for display, or mark the Workbench as approximate.
4. **Small inconsistencies.** The README says 82 guided experiments and the browser says 83. The finite-field caption still reads "1 preimages each".
5. **Limits that remain.** Network legs still have dimension three. The three-legged tensor is 2 × 2 × 2 only. The finite lab stops at modulus 16.

### What it now does well

- **Three legs** is the best single screen in the tool. Inputs, slices, three flattenings, Smith factors, orders, and the reachable outputs modulo 2 to 16 are on one page, all exact, and the page says in words that its ranks are matrix ranks and not tensor rank.
- **Evidence labels have held up under growth.** The memory panel says its Lean buttons open exported statements and do not run the kernel. The formal folder says its report is "not a signed attestation". The scaling note says ambient iterations are view-only.
- **It asks to be reviewed.** `REVIEW.md` lists claims per version and asks for attempts to falsify them. That is the right habit.

### What I would do next

1. **Stop adding tabs until the existing ones have been used by someone.** Sixteen versions in one evening is more than a reviewer, or a reader, can follow. One week with no new feature and a list of what broke would be worth more than version 0.30.
2. **Add the licence.** It is a one-file change and has been outstanding since the first report.
3. **Compute one growth rate.** The research is about the limit of valuation divided by 2<sup>n</sup> under iteration. The Three legs tab has the tensor and exact integers; iterating the diagonal map a few steps and plotting the content valuation would connect the tool to Papers I to VI directly. The cyclic family with exponents (1, 3, 30) should show 0, 1, 4, 11, 25, 53.
4. **Then the drift lesson**, which needs only a valuation readout on a chain of integer matrices.
5. **Make dependencies honest**, by the delete-and-recheck test in finding 1.

### Answers to the review brief's two questions

- *Should dependencies distinguish a rewrite actually used from a theorem that follows by normalisation?* Yes; see finding 1.
- *Which hypothesis needs an explicit type before extending beyond endomorphisms?* The source and target space of every map. With one space, every composition is defined; with several, `A*B` needs the target of B to be the source of A, and a bracket needs both to be endomorphisms of the same space. The coefficient ring is the second: polarisation recovers a bilinear form from its diagonal only when 2 is invertible, which the bilinear-forms desk already shows modulo 4.

<details><summary>Second test program (run as: node --experimental-strip-types probe2.mjs /path/to/Tensor-Space)</summary>

~~~javascript
import { pathToFileURL } from 'node:url'
const dir = process.argv[2]; const imp = (f) => import(pathToFileURL(dir + '/' + f).href)
const X = await imp('src/algebra/exact.ts'); const M = await imp('src/proofs/memory.ts'); const R = await imp('src/algebra/residues.ts')
const St = await imp('src/proofs/statements.ts'); const It = await imp('src/geometry/iteration.ts')
let fails = 0; const ok = (name, cond, extra = '') => { console.log((cond ? 'PASS ' : 'FAIL ') + name + (extra ? '  ' + extra : '')); if (!cond) fails++ }
let seed = 99; const rnd = (n) => { seed = (seed * 1103515245 + 12345) % 2147483648; return seed % n }
// --- Smith factors against an independent method: count solutions of A x = 0 modulo p^k
function kernelCount(a, q) { const n = a[0].length; let c = 0; const v = Array(n).fill(0)
  const rec = (i) => { if (i === n) { if (a.every((r) => r.reduce((s, x, j) => s + Number(x) * v[j], 0) % q === 0)) c++; return } for (let t = 0; t < q; t++) { v[i] = t; rec(i + 1) } }
  rec(0); return c }
let bad = 0, n = 0
for (let t = 0; t < 400; t++) { const shape = [[2, 2], [3, 3], [2, 4], [2, 3]][rnd(4)]; const p = [2, 3][rnd(2)], k = p === 2 ? 3 : 2, q = p ** k
  const a = Array.from({ length: shape[0] }, () => Array.from({ length: shape[1] }, () => BigInt([0, 1, p, p * p, rnd(9) - 4, 2, 6][rnd(7)])))
  let prof; try { prof = X.profile(a, p, k) } catch { continue }
  // kernel of x -> A x on (Z/q)^n has size q^(n - channels) * prod p^min(k, e_i)
  const pred = BigInt(q) ** BigInt(shape[1] - prof.orders.length) * prof.orders.reduce((s, e) => s * BigInt(p) ** BigInt(Math.min(k, e)), 1n)
  n++; if (BigInt(kernelCount(a, q)) !== pred) bad++
  const img = X.imageSizes(a, p, k).at(-1); if (img.image * BigInt(kernelCount(a, q)) !== BigInt(q) ** BigInt(shape[1])) bad++ }
ok('Smith orders and image sizes agree with brute-force kernel counts', bad === 0, bad + ' of ' + n + ' matrices')
// --- hyperdeterminant against Cayley's classical 12-term formula; flattenings
bad = 0
for (let t = 0; t < 2000; t++) { const T = Array.from({ length: 8 }, () => BigInt(rnd(13) - 6)); const [a, b, c, d, e, f, g, h] = T
  const cl = a*a*h*h + b*b*g*g + c*c*f*f + d*d*e*e - 2n*(a*b*g*h + a*c*f*h + a*e*d*h + b*c*f*g + b*d*e*g + c*d*e*f) + 4n*(a*d*f*g + b*c*e*h)
  if (cl !== X.cayley(T)) bad++
  for (let ax = 0; ax < 3; ax++) { const F = X.flatten(T, ax); if (F.length !== 2 || F[0].length !== 4 || [...F[0], ...F[1]].map(String).sort().join() !== T.map(String).sort().join()) bad++ } }
ok("hyperdeterminant equals Cayley's formula; flattenings are 2 x 4 rearrangements", bad === 0)
const W = [0n, 1n, 1n, 0n, 1n, 0n, 0n, 0n], GHZ = [1n, 0n, 0n, 0n, 0n, 0n, 0n, 1n]
console.log('   W tensor: hyperdeterminant', String(X.cayley(W)), ' flattening Smith factors', [0, 1, 2].map((ax) => X.smith(X.flatten(W, ax)).join(',')).join(' | '), '; diagonal tensor: hyperdeterminant', String(X.cayley(GHZ)))
// --- output grid against an independent enumeration
bad = 0
for (let t = 0; t < 60; t++) { const q = [2, 3, 4, 8][rnd(4)]; const T = Array.from({ length: 8 }, () => BigInt(rnd(2 * q + 1) - q)); const g = X.outputGrid(T, q)
  const all = new Set(), diag = new Set(); const vs = []; for (let a = 0; a < q; a++) for (let b = 0; b < q; b++) vs.push([BigInt(a), BigInt(b)])
  for (const x of vs) for (const y of vs) { const z = X.branch(T, x, y).map((v) => ((Number(v % BigInt(q)) + q) % q)); all.add(z.join()); if (x === y) diag.add(z.join()) }
  if (all.size !== g.independent || diag.size !== g.diagonal) bad++ }
ok('output grid counts (independent and equal inputs) agree with direct enumeration', bad === 0)
const wc = [1n, 0n, 0n, 0n, 0n, 0n, 0n, 2n]
console.log('   diag(1,2)-type copy tensor outputs at moduli 2,4,8:', [2, 4, 8].map((q) => X.outputGrid(wc, q).independent).join(', '))
// --- state count against the paper's values
const sc = (p, N, h) => Array.from({ length: h + 1 }, (_, i) => String(M.stateCount(p, N, h, h - i))).join(',')
ok('state counts: 2x2 mod 8', sc(2, 4, 3) === '1096,1096,2176,4096', sc(2, 4, 3)); ok('state counts: N=2 mod 9', sc(3, 2, 2) === '17,33,81', sc(3, 2, 2)); ok('state counts: N=2 mod 16', sc(2, 2, 4) === '46,46,88,160,256', sc(2, 2, 4))
// --- interpolation and biquadratic evaluation
bad = 0; const pts = [[1, 0], [0, 1], [1, 1]]
for (let t = 0; t < 2000; t++) { const v = Array.from({ length: 9 }, () => rnd(17) - 8); const C = M.interpolate(v); pts.forEach((x, i) => pts.forEach((y, j) => { if (M.biquad(C, x, y) !== v[3 * i + j]) bad++ })) }
ok('interpolate then evaluate returns the nine sample values', bad === 0)
const seen = new Set(); for (let code = 0; code < 19683; code++) { let c = code; const v = Array.from({ length: 9 }, () => { const d = c % 3; c = (c - d) / 3; return [1, 2, 0][d] }); const C = M.interpolate(v); seen.add(pts.flatMap((x) => pts.map((y) => M.capped(((M.biquad(C, x, y) % 4) + 4) % 4, 2, 2))).join('')) }
ok('all 19,683 cap-two tables are realised', seen.size === 19683)
// --- cycles of the nine-cell predecessor map
const cyc = (s) => M.cycles(s, 0, 8).order.map((r) => r.length).sort().join(',')
ok('mixed signs give one nine-cycle, constant signs three three-cycles', cyc([1, 1, -1]) === '9' && cyc([1, -1, 1]) === '9' && cyc([1, 1, 1]) === '3,3,3' && cyc([-1, -1, -1]) === '3,3,3', [cyc([1, 1, -1]), cyc([1, 1, 1])].join(' / '))
ok('removing one cell: all nine lost by step 8 for mixed signs, three for constant signs', M.cycles([1, 1, -1], 0, 8).lost.filter(Boolean).length === 9 && M.cycles([1, 1, 1], 0, 8).lost.filter(Boolean).length === 3)
const w1 = M.wordState('0101'), w2 = M.wordState('1010'); ok('word memory: 0101 and 1010 give 5 and 10 over 16 and the same least rotation', w1.d === 5 && w2.d === 10 && w1.least === w2.least && w1.essential, w1.d + ',' + w2.d + ',' + w1.least)
// --- finite observation lab
const o1 = R.observe([1, 0, 0, 2], [1, 0, 0, 0], 2, 3, false, true), o2 = R.observe([1, 0, 0, 2], [1, 0, 0, 0], 2, 2, false, true), o3 = R.observe([0, 1, -1, 0], [0, 0, 0, 0], 2, 3, true, false), o4 = R.observe([0, 1, -1, 0], [0, 0, 0, 0], 2, 3, false, false)
ok('hidden square: diag(1,2) and diag(1,0) squared agree modulo 4 and differ modulo 8', o2.different === 0 && o1.different > 0, 'differences at cap 3: ' + o1.different + ', first witness ' + JSON.stringify(o1.first))
ok('alternating matrix against zero: invisible on tied inputs, visible on independent ones', o3.different === 0 && o4.different > 0)
// --- lemma checker
const good = Object.entries(St.scripts).every(([k, s]) => { try { St.prove(s); return true } catch { return false } })
ok('the four bundled lemma notebooks check', good)
const mustFail = [['false identity', 'lemma F(A,B): A*B = B*A\ncheck'], ['Jacobi with a sign changed', 'lemma J(A,B,C): [A,[B,C]] + [B,[C,A]] - [C,[A,B]] = 0\ncheck'], ['assumption removed but still used', 'lemma C(A,B,C): (A*B)*C = (B*A)*C\nuse assumption1()\ncheck'], ['conditional lemma reused', 'lemma C(A,B): A*B = B*A\nassume A*B = B*A\nuse assumption1()\ncheck\nlemma D(X,Y): X*Y = Y*X\nuse C(X,Y)\ncheck'], ['wrong argument count', St.scripts['Product of three'].replace('use Product(A,C,D)', 'use Product(A,C)')]]
for (const [name, src] of mustFail) { let msg = ''; try { St.prove(src) } catch (e) { msg = e.message } ok('lemma checker rejects: ' + name, !!msg, msg.slice(0, 70)) }
let t1 = ''; try { St.prove('lemma T(A,B,C): [A*B,C] = A*[B,C] + [A,C]*B\ncheck\nlemma Q(A,B): (A-B)*(A+B) = A*A + A*B - B*A - B*B\ncheck\nlemma Z(A): [A,A] = 0\ncheck') ; t1 = 'ok' } catch (e) { t1 = e.message }
ok('lemma checker accepts three further true identities', t1 === 'ok', t1)
// --- repeated scaling
const rot = (a) => [Math.cos(a), -Math.sin(a), 0, Math.sin(a), Math.cos(a), 0, 0, 0, 1]; const P = It.iterateMatrix(rot(0.35), 1.25, 3)
const col = Math.hypot(P[0], P[3], P[6]); ok('(sA)^3 with s = 1.25 and A a rotation stretches lengths by 1.953125', Math.abs(col - 1.953125) < 1e-12, String(col))
console.log(fails ? fails + ' FAILED' : 'all passed')
~~~
</details>

## For Astra to check

- The rank report: confirm with `rank` on twice the identity at p = 2.
- Whether the priority I propose conflicts with reasons I do not know for building curvature and the Lean reader first.
- The test program is in the fold below; it runs with Node 24 and needs no packages.

<details><summary>How to rerun the tests</summary>

Save the program below as `probe.mjs` anywhere, then run `node --experimental-strip-types probe.mjs /path/to/Tensor-Space`. It imports the tool's own modules and compares them with independent calculations. It prints PASS or FAIL per line; at commit 049b49b the only FAIL is the modular rank line.

~~~javascript
import { pathToFileURL } from 'node:url'
const dir = process.argv[2]
const imp = (f) => import(pathToFileURL(dir + '/' + f).href)
const { rank, det, dot, parse, fmt, chain } = await imp('math.ts')
const C = await imp('curvature.ts')
const D = await imp('deviation.ts')
const P = await imp('proof.ts')
const S = await imp('spaces.ts')
const G = await imp('diagonal.ts')
const L = await imp('lean-reader.ts')
const z = (rows) => rows.map((r) => r.map((x) => [x, 0]))
let fails = 0
const ok = (name, cond, extra = '') => { console.log((cond ? 'PASS ' : 'FAIL ') + name + (extra ? '  ' + extra : '')); if (!cond) fails++ }

// 1. modular rank: brute force over F_p against rank()
function bruteRank(m, p) { // Gaussian elimination mod p
  const a = m.map((r) => r.map((x) => ((x % p) + p) % p)); let r = 0
  const inv = (x) => { for (let y = 1; y < p; y++) if ((x * y) % p === 1) return y }
  for (let c = 0; c < a[0].length && r < a.length; c++) {
    let piv = a.findIndex((row, i) => i >= r && row[c]); if (piv < 0) continue
    ;[a[r], a[piv]] = [a[piv], a[r]]; const k = inv(a[r][c]); a[r] = a[r].map((x) => (x * k) % p)
    for (let i = 0; i < a.length; i++) if (i !== r && a[i][c]) { const f = a[i][c]; a[i] = a[i].map((x, j) => (((x - f * a[r][j]) % p) + p) % p) }
    r++ }
  return r }
let rnd = 12345; const R = (n) => { rnd = (rnd * 1103515245 + 12345) % 2147483648; return rnd % n }
let bad = [], n = 0
for (const p of [2, 3, 5, 7, 11]) for (let t = 0; t < 4000; t++) {
  const m = [0, 1, 2].map(() => [0, 1, 2].map(() => R(2 * p + 1) - p)); n++
  const a = rank(z(m), p), b = bruteRank(m, p)
  if (a !== b) bad.push([p, JSON.stringify(m), a, b]) }
ok('modular rank of raw 3x3 integer matrices vs elimination', bad.length === 0, bad.length + '/' + n + ' differ; first: ' + (bad[0] || ''))
const byKind = {}; for (const b of bad) { const k = 'tool ' + b[2] + ' true ' + b[3]; byKind[k] = (byKind[k] || 0) + 1 } console.log('   kinds', byKind)
console.log('   rank(2I mod 2) =', rank(z([[2,0,0],[0,2,0],[0,0,2]]), 2), ' rank(vector (2,4,6) mod 2) =', rank(z([[2],[4],[6]]), 2))
// same after reduction (what Spaces does through compose)
bad = 0; for (const p of [2, 3, 5]) for (let t = 0; t < 3000; t++) { const m = [0, 1, 2].map(() => [0, 1, 2].map(() => R(2 * p + 1) - p)); const c = S.compose([{ m: z(m) }], p); if (S.fieldInfo(c, p).rank !== bruteRank(m, p)) bad++ }
ok('Spaces path (compose then fieldInfo) rank vs elimination', bad === 0, bad + ' differ')

// 2. curvature: random algebraic curvature tensors
function randomCurv() { let m = C.combine(() => 0); for (let i = 0; i < 6; i++) for (let j = i; j < 6; j++) if (!(i === 2 && j === 3)) m = C.edit(m, i, j, R(13) - 6); return m }
let worst = { ricW: 0, recon: 0, bian: 0, sym: 0, orth: 0, trE: 0 }
for (const lor of [false, true]) for (let t = 0; t < 300; t++) {
  const m = randomCurv(); const { ric, scalar, E, parts } = C.decompose(m, lor); const g = C.signs(lor)
  const rw = C.contract(parts[0], lor).flat().reduce((s, x) => Math.max(s, Math.abs(x)), 0); worst.ricW = Math.max(worst.ricW, rw)
  for (let a = 0; a < 6; a++) for (let b = 0; b < 6; b++) worst.recon = Math.max(worst.recon, Math.abs(parts[0][a][b] + parts[1][a][b] + parts[2][a][b] - m[a][b]))
  for (const part of parts) { worst.bian = Math.max(worst.bian, Math.abs(C.entry(part, 0, 1, 2, 3) + C.entry(part, 0, 2, 3, 1) + C.entry(part, 0, 3, 1, 2))); for (let a = 0; a < 6; a++) for (let b = 0; b < 6; b++) worst.sym = Math.max(worst.sym, Math.abs(part[a][b] - part[b][a])) }
  worst.trE = Math.max(worst.trE, Math.abs(C.range.reduce((s, i) => s + g[i] * E[i][i], 0)))
  // orthogonality under the metric-induced inner product on pairs
  const ip = (X, Y) => { let s = 0; for (let a = 0; a < 6; a++) for (let b = 0; b < 6; b++) s += X[a][b] * Y[a][b] * g[C.pairs[a][0]] * g[C.pairs[a][1]] * g[C.pairs[b][0]] * g[C.pairs[b][1]]; return s }
  worst.orth = Math.max(worst.orth, Math.abs(ip(parts[0], parts[1])), Math.abs(ip(parts[0], parts[2])), Math.abs(ip(parts[1], parts[2])))
  // independent Ricci by full 256 component sum
  for (let j = 0; j < 4; j++) for (let l = 0; l < 4; l++) { let s = 0; for (let i = 0; i < 4; i++) s += g[i] * C.entry(m, i, j, i, l); if (Math.abs(s - ric[j][l]) > 1e-9) worst.recon = 99 } }
ok('Weyl part is Ricci-flat, both signatures', worst.ricW < 1e-9, 'max ' + worst.ricW.toExponential(1))
ok('three parts sum to the tensor', worst.recon < 1e-9); ok('each part satisfies the first Bianchi identity and pair symmetry', worst.bian < 1e-9 && worst.sym < 1e-9)
ok('trace-free Ricci has zero trace', worst.trE < 1e-9); ok('three parts mutually orthogonal', worst.orth < 1e-7, 'max ' + worst.orth.toExponential(1))
for (const lor of [false, true]) { const w = C.preset(2, lor), k = C.preset(1, lor)
  ok('Pure Weyl preset Ricci-flat (lorentz=' + lor + ')', C.contract(w, lor).flat().every((x) => Math.abs(x) < 1e-12))
  ok('Constant preset scalar = 12 (lorentz=' + lor + ')', Math.abs(C.decompose(k, lor).scalar - 12) < 1e-12, 'S=' + C.decompose(k, lor).scalar)
  const Tl = D.tidal(k, true), Tf = D.tidal(k, false)
  console.log('   constant preset lorentz=' + lor + ' tidal light', JSON.stringify(Tl), 'free fall', JSON.stringify(Tf)) }
// light: non-Weyl part acts as Ric(u,u)/2 on the screen
let w2 = 0; for (let t = 0; t < 300; t++) { const m = randomCurv(); const { ric, parts } = C.decompose(m, true); const nw = C.combine((i, j) => parts[1][i][j] + parts[2][i][j]); const T = D.tidal(nw, true); const u = [1, 0, 0, 1]; let ruu = 0; for (let a = 0; a < 4; a++) for (let b = 0; b < 4; b++) ruu += ric[a][b] * u[a] * u[b]
  w2 = Math.max(w2, Math.abs(T[0][0] - ruu / 2), Math.abs(T[1][1] - ruu / 2), Math.abs(T[0][1]), Math.abs(T[1][0])); const TW = D.tidal(parts[0], true); w2 = Math.max(w2, Math.abs(TW[0][0] + TW[1][1])) }
ok('light: Ricci part = Ric(u,u)/2 times identity, Weyl part trace-free', w2 < 1e-9, 'max ' + w2.toExponential(1))
// propagator vs numerical integration of J'' = -TJ
let w3 = 0; for (let t = 0; t < 40; t++) { const m = randomCurv(); const T = D.tidal(m, false); const prop = D.propagator(T); let J = [[1,0,0],[0,1,0],[0,0,1]], V = [[0,0,0],[0,0,0],[0,0,0]]; const h = 1e-4, end = 0.3
  const acc = (J) => J.map((_, i) => J[0].map((_, j) => -[0,1,2].reduce((s, k) => s + T[i][k] * J[k][j], 0)))
  for (let s = 0; s < end / h; s++) { const a = acc(J); const Jn = J.map((r, i) => r.map((x, j) => x + h * V[i][j] + 0.5 * h * h * a[i][j])); const a2 = acc(Jn); V = V.map((r, i) => r.map((x, j) => x + 0.5 * h * (a[i][j] + a2[i][j]))); J = Jn }
  const E = prop(end); for (let i = 0; i < 3; i++) for (let j = 0; j < 3; j++) w3 = Math.max(w3, Math.abs(E[i][j] - J[i][j])) }
ok('closed-form propagator matches numerical integration of J″ = −TJ', w3 < 1e-5, 'max ' + w3.toExponential(1))
// sectional curvature formula against definition R(v,e_j,v,e_j) with v = cos e_i + sin e_k
let w4 = 0; for (let t = 0; t < 200; t++) { const m = randomCurv(); const th = R(628) / 100; const v = [0,0,0,0]; v[0] = Math.cos(th); v[2] = Math.sin(th); let s = 0; for (let a = 0; a < 4; a++) for (let b = 0; b < 4; b++) s += v[a] * v[b] * C.entry(m, a, 1, b, 1); w4 = Math.max(w4, Math.abs(s - C.sectional(m, 0, 1, 2, th))) }
ok('rotating-plane sectional curvature', w4 < 1e-9)

// 3. proof.ts
let w5 = 0; for (let a = -3; a <= 3; a++) for (const sh of [false, true]) for (let t = 0; t < 30; t++) { const x = [R(7) - 3, R(7) - 3]; const f = P.formExample(a, x, sh, 0), h = 1e-5; const p = P.formExample(a, x, sh, h), q = P.formExample(a, x, sh, -h)
  for (let i = 0; i < 2; i++) { w5 = Math.max(w5, Math.abs(f.interior[i] + f.exact[i] - f.lie[i]), Math.abs((p.pullback[i] - q.pullback[i]) / (2 * h) - f.lie[i])) } if (f.d !== 2 * a || f.q !== 2 * (x[0] + x[1]) ** 2) w5 = 99 }
ok('Cartan formula, pullback derivative, dα = 2a, vᵀMv = 2(x+y)²', w5 < 1e-6, 'max ' + w5.toExponential(1))
let d2 = true; for (let p = 0; p <= 4; p++) { const { second } = P.formPaths(p); const sum = {}; for (const u of second.flat()) sum[u.legs.join('')] = (sum[u.legs.join('')] || 0) + u.coeff; if (Object.values(sum).some((x) => x)) d2 = false; console.log('   d² paths, degree', p, ':', second.flat().length, 'terms') }
ok('d² terms cancel in pairs for every degree', d2)

// 4. replay: tool vs independent brute force over all vectors mod p (diagonal question)
let w6 = 0, cnt = 0; for (const mod of ['2', '3', '4', '5']) for (let t = 0; t < 1500; t++) { const p = +mod; const left = Array.from({ length: 9 }, () => String(R(9) - 4)); const right = left.map((v) => (R(3) ? v : String(+v + R(2 * p + 1) - p))); for (const question of ['diagonal', 'ordered']) { cnt++
  const r = G.replay({ format: 'atg.diagonal/1', modulus: mod, question, left, right, moves: [] }); let differ = false
  const vs = []; for (let a = 0; a < p; a++) for (let b = 0; b < p; b++) for (let c = 0; c < p; c++) vs.push([a, b, c])
  const ev = (A, x, y) => { let s = 0; for (let k = 0; k < 9; k++) s += x[Math.floor(k / 3)] * +A[k] * y[k % 3]; return ((s % p) + p) % p }
  if (question === 'diagonal') { for (const x of vs) if (ev(left, x, x) !== ev(right, x, x)) { differ = true; break } } else { outer: for (const x of vs) for (const y of vs) if (ev(left, x, y) !== ev(right, x, y)) { differ = true; break outer } }
  if (differ !== !!r.witness) w6++ } }
ok('replay verdict (witness exists) equals brute force over all inputs mod 2,3,4,5', w6 === 0, w6 + '/' + cnt + ' differ')
const rej = (s) => { try { G.replay(s); return false } catch { return true } }
const base = { format: 'atg.diagonal/1', modulus: '0', question: 'diagonal', left: Array(9).fill('2'), right: '232122222'.split(''), moves: [[2, 4]] }
ok('accepts the cancelling pair [2,4]', !rej(base)); ok('rejects repeated group', rej({ ...base, moves: [[2, 4], [2, 4]] })); ok('rejects [2,4] for ordered question', rej({ ...base, question: 'ordered' }))
ok('rejects nonvanishing group', rej({ ...base, right: '242122222'.split('') })); ok('rejects leading zeros / non-canonical', rej({ ...base, left: ['02', ...Array(8).fill('2')] }))
const m4 = G.replay({ format: 'atg.diagonal/1', modulus: '4', question: 'diagonal', left: Array(9).fill('0'), right: '200000000'.split(''), moves: [] }); ok('mod 4: skew diag(2,0,0) refuted at e1', !!m4.witness && m4.witness.x.join('') === '100')

// 5. parse / fmt
const cases = ['3', '-2.5', 'i', '-i', '2+3i', '1-i', '.5i', '−4', '+i', '2i']; console.log('   parse:', cases.map((c) => c + '→' + fmt(parse(c))).join('  '))
for (const badIn of ['1e3', '2+', 'abc', '1+2', '']) { let thrown = false; try { parse(badIn) } catch { thrown = true } console.log('   parse("' + badIn + '")', thrown ? 'rejected' : 'accepted as ' + JSON.stringify(parse(badIn))) }
console.log(fails ? fails + ' FAILED' : 'all passed')
~~~
</details>
