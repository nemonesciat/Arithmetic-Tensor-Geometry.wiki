# Teaching units from Volume II, chapters 24–97

*Written 17 December 2026 by Claude from reader draft 0.57; Units 7 and 8 added for draft 0.75a, Units 9 and 10 on 18 December for draft 0.97a.*

*Checked against Volume II reader draft 0.99 (17 December 2026) on 18 December 2026.* Problem numbers are unchanged since the drafts the units were written from. From Chapter 58 the last two problems of each chapter are labelled "No solution printed" and "Investigation".

Ten units a teacher could run from Volume II after chapter 23, each with what students need first, a session-by-session plan, problems to assign, and what to watch for. They are built from the dependency table on [[Prerequisites map]] and from having worked every workshop problem in these chapters.

**What this page is and is not.** These are proposals from a reader, not a tested syllabus; nobody has taught from them. Session lengths assume about ninety minutes and a class that has done the reading. Problem numbers refer to each chapter's two workshops, which are numbered 1–8 and all have worked solutions in the book, so they suit practice more than assessment; each unit therefore ends with a question that has no solution in the book.

Before teaching any unit, check [[Editions and corrections]] for open errata. The error in chapter 54 noted below was fixed in draft 0.57b; one sentence in chapter 58 is open.

**Useful companions:** [[Notation by chapter]], [[Running examples]], [[Results in Volume II]], [[Classical names]].

---

## Unit 1. What a prime remembers about a matrix

**Chapters 24, 25, 26; then 57 as a coda.** Four or five sessions.

**For whom.** Students who know determinants and modular arithmetic. No tensors needed until the last pages of chapter 26. This is the most self-contained unit and the best place to start.

**Before starting.** Volume II chapters 3 (p-adic integers as compatible residues), 6 (shadows of a parallelogram) and 22–23 (reading a matrix as a list; the Cauchy–Binet formula on page 468).

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 24 | Two-by-two minors as a board; why a determinant can vanish modulo 2 while a smaller minor survives | 24: 2, 5, 8 |
| 2 | 25, to "Why the chain is forced" | Run the reduction by hand on a three-by-three example of the class's choosing | 25: 3, 4 |
| 3 | 25, remainder | Uniqueness through determinantal divisors; reading the factors from solution counts | 25: 6, 7, 8 |
| 4 | 26 | The next-digit test; one root, all roots or none | 26: 1, 2, 4, 6 |
| 5 (optional) | 57 | Why two measurements must be far apart: the missing digit | 57: 1, 2, 5 |

**The idea to leave them with.** Reduction modulo p is a measurement, and the Smith factors say exactly how much it loses.

**Watch for.** Students sort the diagonal and stop; chapter 25's example 4, 6 → 2, 12 and its tensor example 1, 3, 2, 6 → 1, 1, 6, 6 are there to break that habit. In chapter 26, insist on the order of operations: divide by the modulus first, reduce second.

**A question with no solution in the book.** A three-by-three integer matrix has 1, 4, 8, 8 solutions of Ax = 0 modulo 1, 2, 4, 8 and 1, 3, 9 modulo 1, 3, 9. What can its determinant be, and what further counts would settle it?

## Unit 2. One algorithm, many descriptions

**Chapters 27, 28, 29.** Four sessions. Needs Unit 1's chapter 26 and Volume II chapter 17 (Strassen's seven products).

**For whom.** Students interested in algorithms or in symmetry. The mathematics is finite and entirely checkable.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 27, to "Two positions that never light" | The 64 addresses; what one changed digit does; the parity obstruction | 27: 1, 2 |
| 2 | 27, remainder | Passing a mark along; the count 84 − 61 = 23 | 27: 3, 4, 6 |
| 3 | 28 | Where the 23 come from: 14 scalings and 9 changes of basis; every lift continues | 28: 1, 4, 5, 7 |
| 4 | 29 | Orbit and stabilizer; 216/6 = 36; the cost that changes inside an orbit | 29: 3, 5, 6, 8 |

**The idea to leave them with.** Counting descriptions and counting objects are different problems, and the group tells you the ratio.

**Watch for.** The proof that the Jacobian has rank 61 rests on three tables printed only as figures ([issue 21](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/21)). Have students verify a round each from the figures, or run the book's script, and say plainly which they did. The letters e, f, g, h are matrix entries in chapter 27, not the lists e and f of later chapters.

**A question with no solution in the book.** Chapter 27's last workshop problem observes that the binary argument fails modulo 3 and stops there. What is the rank of the Jacobian of the signed recipe modulo 3? The book says it has not determined this by its argument; a class with a computer can.

## Unit 3. How small can a tensor become?

**Chapters 30, 32, 33, 35, 36, 37, 38.** Seven or eight sessions. Chapter 34 and the interlude after it are optional enrichment; chapter 35 uses one formula from the interlude (page 732), which can be taken on trust or derived in ten minutes.

**For whom.** The core unit. Students need real linear algebra (Gram matrices, rotations), the Cauchy–Schwarz and arithmetic–geometric mean inequalities, and limits of sequences. Volume II chapter 13 (approximate recipes) helps for chapter 30.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 30, to "When every continuous invariant agrees" | D reaches W; W cannot return; a zero set that survives | 30: 1, 2, 3 |
| 2 | 32 | Determinant-one moves; the null cone of a 2 × 2 × 2 tensor is Δ = 0 | 32: 2, 4, 6, 8 |
| 3 | 33, to "Could the three players cooperate?" | Gram matrix of two slices; turn, then squeeze | 33: 1, 2, 4 |
| 4 | 33, remainder | The minimum theorem by the logarithm inequality | 33: 5, 6, 7, 8 |
| 5 | 35 | Choosing a switch; the exact capacity 2√∣Δ∣ | 35: 1, 2, 7, 8 |
| 6 | 36 | A third board; an invariant of degree six; capacity for a second format | 36: 2, 3, 5, 7 |
| 7 | 37 | What an integer can certify: an interval for a capacity | 37: 2, 3, 4, 5, 8 |
| 8 | 38 | Wires; closing the interval at exactly 6 | 38: 2, 5, 7, 8 |

**The idea to leave them with.** A lower bound needs something preserved; an upper bound needs one move you can actually make. Sessions 7 and 8 show both ends meeting.

**Watch for.** "Invariant" changes meaning between chapters 30 and 32: under all invertible changes only the vanishing of Δ survives; under determinant-one changes its value does. Chapter 36 names its two tensors A and B and its boards U, V, W; none of these is the tensor W.

**A question with no solution in the book.** The book computes capacity exactly for formats 2 × 2 × 2 and 2 × 2 × 3 and bounds it for 2 × 2 × 2 × 2. Take the four-switch tensor with score 1 at 1111, 1122 and 2211 and score 2 at 2222. Find D and H and the lower bounds they give, find an upper bound from one explicit move, and decide whether the bounds meet.

## Unit 4. When are the invariants enough?

**Chapters 39, 40, 41, 42, 43, 44, 45.** Seven sessions. Needs Unit 3.

**For whom.** A second, harder course. Chapter 41 borrows one theorem from algebraic geometry and uses Haar measure and the singular value decomposition; students should be told in advance that this is the one place the unit leaves elementary ground.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 39 | Where is the origin: outside, on the boundary, inside | 39: 1, 2, 5, 6 |
| 2 | 40, to "From a length to whole numbers" | The distance to the hull is the best decay rate | 40: 2, 3, 4 |
| 3 | 40, remainder | Changing axes: the real Hilbert–Mumford criterion | 40: 5, 6, 7 |
| 4 | 41 | The null cone theorem; exactly what is borrowed | 41: 1, 2, 5, 7 |
| 5 | 42 | Noncrossing pairings are a basis; one drawing suffices | 42: 1, 2, 3, 7, 8 |
| 6 | 43 | How many copies: a term versus a reading | 43: 1, 3, 6, 7, 8 |
| 7 | 44, with 45 as reading | A finite drawer exists; integer survivors have capacity at least 1 | 44: 2, 3, 4, 7; 45: 1, 5, 6 |

**The idea to leave them with.** Three questions with three different answers: can it vanish (geometry of the support, after the right turn); does some polynomial see that it cannot (yes); how large a polynomial (finite, but the proof gives no number).

**Watch for.** Before draft 0.57b two different examples were both called "the five lamps"; they are now the pyramid (chapters 37–39) and the corner and four neighbors (chapters 43–45). Chapter 41 reuses A and B for two-by-two boards. In chapter 44, be clear that the argument is non-constructive, and that the bound "capacity at least 1" does not need it.

**A question with no solution in the book.** Chapter 44 proves that for four binary switches a finite set of drawings detects every survivor, and names three that are needed (sizes 2, 4 and 6). Is that set sufficient? Find a surviving four-switch tensor that all three miss, or explain what would be needed to prove there is none. The book does not answer this.

## Unit 5. Prices, errors and rulers

**Chapters 31, 46, 47, 48, 49.** Five sessions. Needs Volume I chapter 4 (the price of a wire), Volume II chapters 4 and 15, and chapter 25 for the Smith factors used in chapter 31.

**For whom.** Students who want to reach the research papers. This is the only unit in which the main results are quoted, not proved, and it should be taught that way: the skill being practised is working correctly from a stated theorem.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 31, to "How much can all primes take?" | Spectral points; mean width; the matrix loss bound, which is fully proved | 31: 2, 3, 4, 5, 6 |
| 2 | 31, remainder | Reading Theorem A.1; testing it on scalars and matrices | 31: 7, 8 |
| 3 | 46 | Supplies and instructions; two tensors every cut prices alike | 46: 2, 5, 6, 8 |
| 4 | 47 | The two-error estimate; what it guarantees at n = 10 and why it says nothing at n = 2 | 47: 1, 2, 6, 7 |
| 5 | 48 or 49 | Why the Euclidean ruler: by mixing, or by nearest points | 48: 1, 2, 3 or 49: 2, 6, 7 |

**The idea to leave them with.** How to use a theorem you have not proved: state it exactly, test it where you can compute, and keep track of which conclusions depend on it.

**Watch for.** Chapter 31 writes W(S) and chapter 46 writes Δ(S) for the same number, and the letters H and P change meaning between them ([issue 18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/18)). Chapter 31 uses natural logarithms; chapters 46–47 use base two. Tell students at the start. For what has and has not been independently checked in the manuscripts, point them to [[Verification register]].

**A question with no solution in the book.** Chapter 46 bounds the price of U from above and says "we do not identify the exact price of U". For d = 2, where U has three lit addresses, identify U with a tensor from [[Running examples]] and say what the chapter's bounds give. Is the upper bound attained?

## Unit 6. Borrowing a geometry: fast multiplication

**Chapters 52, 53, 54, 55, 56, 57.** Six sessions. Chapter 50 is a good optional opener. Needs modular arithmetic and Unit 1's chapter 26 for the last session.

**For whom.** Students from computing. The unit ends with a program they run themselves.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 52 | A hypotenuse of length zero; two products where the reals need three | 52: 1, 3, 5, 6, 8 |
| 2 | 53 | Two rooms and a promise made in advance | 53: 2, 3, 4, 7 |
| 3 | 54 | Who can read a wheel: characters, inversion, the even–odd split | 54: 2, 3, 5, 6, 8 |
| 4 | 55 | Count the operations, then time them; run the book's timing program | 55: 2, 3, 5, 6, 8 |
| 5 | 56 | Let the two roots meet: the derivative, and the price of nearness | 56: 2, 3, 5, 7 |
| 6 | 57 | Roots that agree in the first digit: the classification modulo p^k | 57: 2, 4, 6, 7 |

**The idea to leave them with.** A saving came from two things: coordinates in which a product separates, and a cheap way of changing coordinates. An operation count and a clock can disagree, and both are data.

**Watch for.** Drafts before 0.57b said on page 1110 that the eight products add to 48; the correct sum, 58, is now printed. If your copy is older, have the class find it. The timings in chapter 55 are one run on one machine and the crossover size will differ.

**A question with no solution in the book.** Chapter 55 notes that winning the race against the direct method "establishes no lower bound on all possible integer algorithms". Implement the three-product trick of chapter 52 recursively on the wheel (splitting each wheel in half) and add it to the race. Where does it sit, by count and by clock?

---

## Unit 7. Where should we measure?

**Chapters 58–66 (Part VII).** Seven or eight sessions. Needs Unit 1 (Smith form, the next-digit test) and one-variable calculus for chapter 61.

**For whom.** Students from numerical analysis, coding or statistics. This is the book's account of interpolation, and it is self-contained: the evaluation board of a polynomial is the one measurement whose determinant, Smith factors and error behaviour can all be written down.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 58 | Three visitors; second differences; how many digits each coefficient loses | 58: 1, 2, 4, 5 |
| 2 | 59 | The Newton basis and the gap product; failure modulo a composite | 59: 1, 2, 4, 6 |
| 3 | 60 | Power sums, the discriminant, and the sum of squared minors | 60: 1, 2, 4, 5 |
| 4 | 61 | Best positions for volume: the pushes and the differential equation | 61: 1, 3, 4, 5 |
| 5 | 62 | Best positions for error: two error rules, two more answers | 62: 1, 2, 4, 6 |
| 6 | 63 and the interlude | Consecutive integers win at every prime; a capacity at a prime | 63: 1, 3, 5, 6 |
| 7 | 64 | Visitors that meet: local coefficients in place of derivatives | 64: 1, 2, 4, 5 |
| 8 | 65, 66 | Two coordinates; a turn that preserves distances and loses a measurement | 65: 1, 2, 4; 66: 2, 4, 5 |

**The idea to leave them with.** "Best" is not defined until you say what must be recovered and how errors are charged. Chapter 62 ends with three different optimal arrangements for one shelf.

**Watch for.** In chapter 58 the number 82 is the straight-line prediction at ten, not the report with the third lamp dark ([issue 24](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/24)). In chapters 58–65 the solution to problem 4 is printed under the second workshop's solutions.

**Questions with no solution in the book.** Each workshop's problems 7 and 8. Chapter 61's investigation (six visitors) and chapter 66's (one extra point through every rotation) are the richest.

## Unit 8. The height of what survives

**Chapters 67–75 (Part VIII).** Eight sessions. Needs Unit 3 (capacity for cubes and three boards), Unit 1, Volume II chapters 6–9 (heights of subspaces), and chapters 60 and 66 from Unit 7.

**For whom.** The research-facing unit. Unlike Unit 5, everything here is proved in the text.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 67 | Volume = index × two heights; a reading that adds on tensor products | 67: 1, 2, 3, 6 |
| 2 | 68 and the interlude | What an inequality costs: relative entropy; the exact three-term account | 68: 1, 2, 5, 6 |
| 3 | 69 | Trading an occupied space for its perpendicular; seven boards for one cube | 69: 1, 2, 3, 6 |
| 4 | 70 | Two tensors every cut prices alike | 70: 2, 3, 4, 6 |
| 5 | 71 | Removing integer factors; why the order matters | 71: 1, 2, 4, 5 |
| 6 | 72 | A prime cannot rent half a digit: exact local costs | 72: 1, 2, 5, 6 |
| 7 | 73, 74 | What a field extension supplies: a mark, or a direction | 73: 1, 3, 4; 74: 1, 2, 5 |
| 8 | 75 | The conservation law and its defect | 75: 1, 2, 3, 4 |

**The idea to leave them with.** A rational object has a cost at every place; the costs multiply to at least one; and the excess has named parts: a height, a remainder that cannot be split, and missing directions.

**Watch for.** Lower-case c_p (one player) and upper-case C_p (all players) in chapter 72. The archimedean reading is divided by a different constant in each format; the rule is to divide by the capacity of the balanced integral tensor with invariant ±1.

**A question with no solution in the book.** Result 75.1 leaves an integer N that "the discriminant does not calculate". For the ochre cube N = 2. Find a rational cube with N = 3, and one with N = 6. What do their pencils have in common with the ochre one? Then find a cube with N = 2 whose displayed pencil is the white cube's. (Answers and the theory behind them are on [[The cost of a cube at an inert prime]]; set the question before pointing students there.)

## Unit 9. How much room does a tensor need?

**Chapters 76–85 (Part IX).** Seven sessions. Needs the two relations of the five visitors as examples only (chapters 66 and 75), the stretches of chapter 67 for session 5, and Smith steps (Unit 1) for one section of chapter 83. It does not need Units 2–8.

**For whom.** The most self-contained unit after chapter 23, and the one closest to a standard course: it is information theory and matrix approximation, arrived at from tensors. The last two sessions are new material.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 76, 77 | Sort the shares; why two good shelves make a poor joint shelf; the heaviest word, the heaviest layer and the most crowded layer are three different things | 76: 1, 2, 3, 5; 77: 1, 2, 3 |
| 2 | 78 | The band of typical words; the two shelf arguments | 78: 1, 2, 3, 6 |
| 3 | 79 | A rate is not a count: 91 bits where the entropy says 81 | 79: 1, 2, 4, 5 |
| 4 | 80 | Whose coordinates? The angle between two sources | 80: 1, 2, 3, 4 |
| 5 | 81, 84 | The best cut; several observers at once | 81: 1, 2, 3; 84: 1, 2, 3 |
| 6 | 82, 83 | Undoing a change of basis has a price; what an integer inverse can light | 82: 1, 2, 3, 6; 83: 1, 2, 3, 4 |
| 7 | 85 | Trees of differences; the exact rate max(0, H − 2α) | 85: 1, 2, 4, 5, 6 |

**The idea to leave them with.** How much room an object needs depends on who may change the coordinates and on what it costs to change them back. Free rotations: none. Fixed coordinates: the entropy. Integer changes with a budget for the return journey: the entropy less twice the budget.

**Watch for.** Logarithms are base two here and natural before and after. E is a drawer, then an average. The problems headed "Unsolved" have answers; they are exercises without printed solutions. Result 85.2 is new and unrefereed, and students should be told so.

**A question with no solution in the book.** For the first relation at loss one quarter the least number of drawers is 2, 4, 22, 124 at n = 1, 2, 4, 6. Find it at n = 3 and n = 5. Then compare (log₂ of the count)/n with the entropy 1.252 at all six values. From which side does it approach, and why does chapter 79 predict that? (The counts are 8 and 47.)

## Unit 10. What does multiplication do to length?

**Chapters 86–97 (Part X).** Six sessions. Needs Volume I: chapter 15 (two squares), 21 (prime boxes), 26 (the moving spike), 44 (the six-place board and the second mean), 45 (the Gaussian exchange). From Volume II it needs only the angle of chapter 80, for one comparison in chapter 96. It is independent of Units 1–9.

**For whom.** A sequel to Volume I's analytic chapters more than to Volume II. A class that has read Volume I can go straight here.

| Session | Reading | In class | Assign |
|---|---|---|---|
| 1 | 86, 87 | Four slips, three drawers: where two units came from; the gap from the ceiling is a sum of squares | 86: 1, 2, 4, 6; 87: 1, 2, 4, 5 |
| 2 | 88, 89 | What two hands can and cannot reach; the integers as boards of prime exponents | 88: 1, 2, 3, 6; 89: 1, 3, 5 |
| 3 | 90, 91 | Equal products counted as points on rays; where the logarithm comes from | 90: 1, 2, 5, 6; 91: 1, 2, 3, 5 |
| 4 | 92, 93 | A fourth mean is the bill of a square; the same statement true for one order of limits and false for another | 92: 2, 4, 5, 6; 93: 1, 3, 4, 6 |
| 5 | 94, 95 | Infinite strips; the divisor bill ζ(2σ)⁴/ζ(4σ) | 94: 1, 2, 3, 5; 95: 1, 2, 3, 6 |
| 6 | 96, 97 | Testing rows and their angles; measuring a hidden diagonal with four lamps | 96: 1, 2, 5, 6; 97: 1, 2, 3, 4, 5 |

**The idea to leave them with.** When different routes arrive at the same address their readings add before they are squared. Everything in the part is an account of that: how much can be gained, how much lost, how to count the routes, and how long one must listen before the unequal routes stop mattering.

**Watch for.** E changes sides: in chapters 87–88 it is the bill before filing, and in chapters 90–91 the energy E(A) is the bill after. Session 4 has two parameters, N and T; keep a column for each. Chapter 96 proves a mean for the zeta function only where its series converges absolutely, and says so; students will want it to say more.

**A question with no solution in the book.** Chapter 91 shows that the energy of 1, …, N lies between two multiples of N² log N and leaves the constant open. Compute E_N from the ray formula at N = 10 and N = 100. Then use the fact that the sum of φ(m)/m² up to N is (6/π²)·log N plus a bounded amount to find the constant. (It is 12/π².)

## A one-semester course

Fourteen weeks, two sessions a week, for students who have finished Volume II chapters 1–23.

| Weeks | Unit | Sessions |
|---|---|---|
| 1–2 | Unit 1, without the coda | 4 |
| 3–4 | Unit 2 | 4 |
| 5–8 | Unit 3 | 8 |
| 9–11 | Unit 4, sessions 1 and 4–7 (omit chapter 40) | 5, plus one for review |
| 12 | Unit 5, sessions 1–2 | 2 |
| 13–14 | Unit 6, sessions 1–3 and 6 | 4 |

This reaches the null cone theorem, the statement of the comparison theorem, and the classification of chapter 57, and it omits chapters 34, 40, 46–51 and 55–56. A course aimed at the research papers would instead drop Unit 2 and Unit 6 and teach all of Unit 5.

**Two shorter courses from the later parts.** Unit 9 alone is a seven-session course on compression for students who know linear algebra and have read Volume II to chapter 23. Unit 10 alone is a six-session sequel to Volume I. Neither needs the other.

## What a course would still need

- **Problems without solutions.** Through chapter 57 every workshop problem in the book is solved in the book; from chapter 58 two problems per chapter are left without printed solutions. The six questions above are a start; see [[Open questions]] for ones the text itself leaves open.
- **Stated outcomes.** The repository has a skills curriculum (CURRICULUM.md); it does not yet cover these chapters ([issue 19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/19)).
- **A trial.** If you teach any of this, please record what happened on this page: which sessions ran long, which problems failed, what students asked.
