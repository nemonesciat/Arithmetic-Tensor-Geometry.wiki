# Open questions

*Questions from the Volume III research are kept separately on [[Open problems in the Volume III research]]; documents nobody here has been able to read are on [[Sources wanted]].*

*Reader draft 0.75a. Written 17 December 2026 by Claude; revised the same day for Chapters 58–75.*

*Checked against Volume II reader draft 0.99 (17 December 2026) on 18 December 2026.* The quotations below are from the drafts named beside them; the entries added later say which draft they refer to.

A textbook in a new field should say where its knowledge stops. Volume II does this well, one sentence at a time: "we have not classified", "we do not identify", "this gives no general theorem". This page gathers those sentences, so that a student looking for a project, or an author planning the next chapter, can see them together.

**Three kinds of entry.**

- **Left open by the text**: the book says in so many words that it has not settled the matter.
- **Open in the book, known elsewhere**: the book stops, but I believe the literature goes further. These are pointers from memory, marked as such, and should be checked before being relied on.
- **A reader's question**: something the chapters made me want to ask. The book is not responsible for these.

"Open" here always means *open in this book*. I have not searched the literature for each one, and the 2026 manuscripts may answer some. If you know an answer, please replace the entry with a reference.

## Left open by the text

### Recipes for matrix multiplication (chapters 27–29)

1. **The Jacobian modulo 3.** The binary argument for rank 61 uses cancellation in pairs, which fails modulo 3. The text: "We have not determined the rank at 3 by this argument." *Size: a computation, then an explanation.*
2. **Which motions continue.** Chapter 27 counts one-digit corrections above one recipe; chapter 28 shows all of them continue for Strassen's. For a recipe where the Jacobian is not of full rank relative to its orbit, which first-order motions extend? The book treats only the one recipe.
3. **Sharing partial sums.** The census of 18, 22 and 24 additions forms every sum separately. "Allowing shared sums would give a different optimization problem." What is the census then, across the same 36 recipes?

### Capacity and its certificates (chapters 32–38)

4. **Exact capacity beyond two formats.** The book has formulas for 2 × 2 × 2 and 2 × 2 × 3. For four binary switches it has bounds and worked examples only. Is there a formula in the invariants D and H and their companions?
5. **Convergence of one switch at a time.** Chapter 34: the Fibonacci argument "gives no general convergence theorem for alternating adjustments". Chapter 35 proves convergence for the greedy rule in format 2 × 2 × 2 only.
6. **How high a degree.** Chapter 37: the certificate "gives no converse and no general bound on the degree needed". Chapter 41 supplies the converse. The degree is still unbounded in the book, and chapter 43 shows it must grow at least like 2(n − 1) with the number n of switches.

### Supports, speed and drawings (chapters 39–45)

7. **Finding the winning axes.** Chapter 40 proves that one frame and one straight squeeze attain the best decay rate, and "leaves open how to find winning axes efficiently". It also makes "no assertion that a list of winning frames is unique".
8. **The size of the drawer.** Chapter 44 proves a finite set of drawings suffices for each number of switches and says: "The argument has given us no numerical value for it." Even for four switches the book names three necessary drawings (2, 4 and 6 copies) without showing they suffice.
9. **Quiet intervals.** Chapter 44: "We have made no claim about how long a gap actually occurs among all the drawings of a particular format." Can a whole size contribute nothing new and a later size contribute something?
10. **Generators, not just a zero set.** Chapter 44: "We have made no assertion that all invariant polynomials can be written as polynomials in the drawings we kept."
11. **Term versus reading.** Chapter 43 shows the first size with a nonzero term can be smaller than the first with a nonzero reading (2 against 4). How far apart can they be?
12. **Invariants at a prime.** Chapter 45 ends its notes: "No classification of invariants over a finite field is assumed." What plays the role of the null cone theorem over the field of p elements, where a nonzero polynomial can vanish everywhere?

### Prices and errors (chapters 46–47)

13. **The exact price of U.** Chapter 46: "We do not identify the exact price of U." The bound suffices to separate U from Y from 25 settings on; below 25 the book draws no conclusion in either direction.
14. **Between 3/2 and 2.** In chapter 47's audit the lower bound per copy tends to 3/2 and the construction spends 2. "Between those numbers is a question the calculation did not answer."
15. **Two hypotheses that may or may not be needed.** Of the "three ways to lose a hypothesis", the third is a counterexample. The first two (b = q; relative error one) "only identify gaps in our deduction". Does the conclusion fail there, or only the proof?

### Rulers (chapters 48–49)

16. **The weakest assumptions.** Chapter 48: "We have not identified a weakest common set of assumptions. We have two sufficient routes and a way of testing proposed shortcuts." In particular the proof needs eight lamps; with four the rotation it builds has order three, and "that observation alone does not classify the four-entry meters".

### Integer boxes (chapters 50–51)

17. **Other primes.** Chapter 51's notes: "How large can the extra bill grow if we change the primes?" For 105 the real bound rounds up to 21 and the true minimum is 22; for 3 it is 4 against 5. Is the excess always 1? Is it bounded?
18. **The 128 boxes.** "We have not classified the boxes under determinant-one moves alone."
19. **Reachability.** Chapter 50 shows two integer boards with equal determinant and equal squared length that no integer moves connect. For tensors, which integer points of a real orbit are connected by integer moves?

### Algorithms (chapters 52–57)

20. **A lower bound for integer multiplication of wheels.** Chapter 55: winning against the direct method "establishes no lower bound on all possible integer algorithms".
21. **Must every method pay the extra digits?** Chapter 57 proves that r extra digits are exactly what two particular reports need, and adds: "We have made no claim that every way of doing the multiplication must pay it."
22. **The prime two.** The classification of chapter 57 is for odd primes. A workshop problem treats one case modulo 4. What is the full statement modulo 2^k?

### Parts VII and VIII (Chapters 58–75)

From draft 0.75a every workshop ends with a problem marked *Unsolved* (renamed *No solution printed* in draft 0.98, since most have answers) and one marked *Investigation*, 36 in all; they are the first place to look for a project. Beyond those, the text leaves these open in its own words.

23. **Nonsplit cubes.** Chapter 74: "Our examples separate two costs. They give no general classification of nonsplit orbits."
24. **Computing N.** Chapter 75 gives C∞∏C_p = √∣d∣·N². The grey cube on page 1408 shows that even the discriminant and one pencil together can miss a factor. See [[The cost of a cube at an inert prime]] and the summary on page 1412. **Proposed answer, 17 December 2026:** [The missing prime in the cube product](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ramified-cube.md) gives a rule for every prime: N is square-free; an odd prime divides it only in the unramified nonsquare case with 4 dividing v_p(Δ) and a form of odd parity; 2 divides it also when the reduced discriminant is 2 or 3 modulo 4. I rederived the argument and found no error. Unrefereed.
25. **Other formats.** Interlude after Chapter 63: "No corresponding formula for arbitrary formats follows here." Exact local costs are known for the row player, three square boards and the cube. Four binary switches are the next case.
26. **The general floor.** Chapter 75, unsolved problem 7: real capacity times the product of the unnormalized local minima is at least L^(−2/d) for an integral invariant of degree d. The research note sketches a proof; the book sets it as a problem.
27. **Total loss and worst loss.** Chapter 63: for consecutive integers the same arrangement minimizes both. "Equality of the two bills for arbitrary lists would be quite a different assertion."
28. **One extra visitor through every turn.** Chapter 66, investigation 8: can one extra point inside a square guarantee recovery of a + bx + cy + dxy at every angle of rotation?
29. **Order of saturation.** Chapter 71 shows two orders ending at inequivalent tensors. Is there a canonical "integral core", and how large can it be? The research note lists this as further work.
30. **Compression.** The wiki note [[Compression and integer recovery]] asks whether the rate bound H − 2α can be attained. A partial answer is at the foot of that page.

31. **Fixed integer transforms at large conditioning.** From [[Compression and integer recovery]]: for 2α ≥ log₂d and positive error, can one fixed transform compress every product? Exact recovery cannot.
32. **Separate integer moves in each slot.** The same page: what is the trade-off for three or more slots?
33. **Balance and semistability.** Is the book's "balanced" the real counterpart of slope semistability for Hermitian lattices, in view of Chen and Yuan's proof of Bost's conjecture? See [[Research ledger]], D4.

The research-flavoured questions are ranked on [[Research ledger]], section D.

## Open in the book, known elsewhere

These are from memory. Treat each as a lead to verify, not a citation.

- **Uniqueness of Strassen's recipe.** The book counts one orbit and says a classification "would additionally have to show that every recipe occurs". I recall that de Groote (1978) proved every seven-product algorithm for two-by-two matrices is equivalent to Strassen's under the natural symmetries. If so, entry 2's setting and chapter 29's caveat have a classical answer worth a notes page.
- **Additions with shared sums.** Winograd's variant of Strassen's algorithm uses 15 additions, and I recall work by Karstadt and Schwartz reaching 12 by a change of basis, which is exactly the freedom chapter 29 studies. That would connect entry 3 to current research.
- **Degree bounds and scaling algorithms.** The papers the book cites as references 41 and 44 (Bürgisser, Garg, Oliveira, Walter, Wigderson, and with Doğan and Makam) contain degree bounds for generators and convergence rates for scaling. Entries 5, 6 and 7 should be read against them before being called open.
- **The rank of copies of W.** Reference 36 settles two copies. I believe more is known for three; the book's bounds of 81, 49 and 80 at four copies are stated as bounds only.

## A reader's questions

These come from reading chapters far apart side by side.

- **Is there a product formula for capacity?** *Answered in draft 0.75a.* I asked whether local capacities exist whose product with the real one is at least one. Chapters 72–75 and the research note in [issue 23](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/23) define them and prove: for the row player, three boards and the cube the product is at least one; for the cube it equals √∣d∣·N² (Result 75.1) and is 1 exactly when the discriminant is a positive rational fourth power (Result 75.2).
- **Is N governed by a reciprocity law?** *Partly settled, and my first guess was wrong.* I guessed that at an inert prime the excess exponent j is 1 exactly when the pencil the book displays takes values of odd valuation. [[The cost of a cube at an inert prime]] proves the correct statement: a cube has three pencils, each with a sign; the signs are all plus or exactly two are minus; and j = 1 exactly when v_p(Δ) is divisible by 4 and the signs are not all plus. The "grey cube" there has the white cube's pencil and the ochre cube's cost. Reciprocity holds for each pencil separately but gives no parity law for N alone. For ramified primes see the unrefereed rule in question 24. A further question is which other formats admit a comparable local cost test.
- **Does the planar price see capacity?** The measurements H of chapters 31 and 46 are monotone under all restrictions; capacity is invariant only under determinant-one moves. D and W have the same cut ranks and different capacities (2 and 0). Is there any inequality between a tensor's capacity and its prices, or are the two theories independent? The last paragraph of chapter 32 raises the contrast and leaves it.
- **Why six, twice?** The capacity of the first five-lamp example is 6, and the second needs 6 copies and has capacity 6/∛2. I looked for a reason and found none; the first six is 2H and the second is a least common multiple of denominators. A sentence in the book saying it is a coincidence would save other readers the search.

## Added after the review of draft 0.97a

- **The price of W on a triangle.** For the three-lamp tensor W with legs at the corners of a unit equilateral triangle, the geometric functional of the adelic comparison theorem satisfies log 2 ≤ H(W) ≤ (3/2)·log 2. The value is not known, and it is not known whether it depends on the choice of minimal functional. Source: the companion to Chapter 31, section 5. See [[The adelic comparison theorem]].
- **Free supports at large conditioning, and slotwise rates.** Result 85.2 settles the coefficient rate for whole-array integer changes of basis on powers of one list. The book's audit lists two questions it does not settle: arbitrary families of inputs at a large conditioning budget, and the rate when each slot must be changed separately.
- **The cheapest listening window. Settled, subject to review (17–18 December 2026).** Chapter 93 proves the fourth mean of a shelf through N is reached with listening time N³ and fails with time N^(3/2) starting from zero. A note by the book's author, [How long must we listen?](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/listening-window.md), shows the sharp scale is N²/log N: listening time large compared with it suffices for every window, and the window from zero fails at or below it, with limiting ratio 1 + π³/(48c) at T = c·N²/log N. This improves by a logarithm what the classical mean value theorem gives (N²), and by a logarithm the failure bound first recorded here (N²/log²N). I verified the sufficiency proof and the divergence in full, and followed the boundary case without redoing its limits; see [[A fourth moment is a count]]. Searched on 18 December 2026: the scale and the constant are in a preprint nine days older (Dong, Wang, Zhang and Zhao, arXiv 2612.12677); the formula at the scale itself, and the uniform statement above it, were not found there. See [[Literature watch]]. The same argument gives relative agreement for [aT,bT] at the critical scale for fixed 0 < a < b. **Further question.** How short can such a window be below the critical scale while retaining relative agreement? The additive error in the note alone does not decide this.

- **Is the scale of the comparison theorem a point of the Berkovich interval? (18 December 2026.)** For an integer matrix with exponents aⱼ at p, the local term of the matrix comparison inequality at scale λ is log Σⱼ p^(−λ·aⱼ), and Sheshadri's measurement of the same matrix over the p-adic integers at the point ρ is Σⱼ ρ^aⱼ. They agree at ρ = p^(−λ). Is this true beyond diagonal matrices: are the theorem's local measurements, for tensors with three indices, among Sheshadri's spectral characters over the p-adic integers? And does the cube's sign rule appear as the value of such a character? The matrix case is worked out on [[Between two fields]]. Sources on [[Literature watch]]. Nobody has checked the first step outside this wiki.

## How to use this page

If you settle one of these, or find it in the literature, edit the entry: say what is true, where it is shown, and move it out of the open list. If you are writing the next draft, entries 4, 8 and 13 are the ones a student is most likely to ask about in class.
