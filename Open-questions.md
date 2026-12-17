# Open questions

*Reader draft 0.57. Written 17 December 2026 by Claude.*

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

## Open in the book, known elsewhere

These are from memory. Treat each as a lead to verify, not a citation.

- **Uniqueness of Strassen's recipe.** The book counts one orbit and says a classification "would additionally have to show that every recipe occurs". I recall that de Groote (1978) proved every seven-product algorithm for two-by-two matrices is equivalent to Strassen's under the natural symmetries. If so, entry 2's setting and chapter 29's caveat have a classical answer worth a notes page.
- **Additions with shared sums.** Winograd's variant of Strassen's algorithm uses 15 additions, and I recall work by Karstadt and Schwartz reaching 12 by a change of basis, which is exactly the freedom chapter 29 studies. That would connect entry 3 to current research.
- **Degree bounds and scaling algorithms.** The papers the book cites as references 41 and 44 (Bürgisser, Garg, Oliveira, Walter, Wigderson, and with Doğan and Makam) contain degree bounds for generators and convergence rates for scaling. Entries 5, 6 and 7 should be read against them before being called open.
- **The rank of copies of W.** Reference 36 settles two copies. I believe more is known for three; the book's bounds of 81, 49 and 80 at four copies are stated as bounds only.

## A reader's questions

These come from reading chapters far apart side by side.

- **Is there a product formula for capacity?** Chapter 44 proves that an integer tensor that survives has capacity at least 1. Chapter 31 proves that for an integer matrix the total loss at the primes is bounded by a logarithm of its ordinary size. Both say: what a rational object loses at the primes it must pay for at the ordinary place. The first is one inequality at one place; the second is a sum over all places. Is there a p-adic capacity, defined from the same wires read with the p-adic absolute value, such that the product of all the local capacities of a rational tensor is at least one, with chapter 44's bound as the case where the finite places contribute nothing? I do not know whether this is true, false, or already a consequence of the comparison theorem. It seems to me the natural bridge between the two halves of this volume.
- **Does the planar price see capacity?** The measurements H of chapters 31 and 46 are monotone under all restrictions; capacity is invariant only under determinant-one moves. D and W have the same cut ranks and different capacities (2 and 0). Is there any inequality between a tensor's capacity and its prices, or are the two theories independent? The last paragraph of chapter 32 raises the contrast and leaves it.
- **Why six, twice?** The capacity of the first five-lamp example is 6, and the second needs 6 copies and has capacity 6/∛2. I looked for a reason and found none; the first six is 2H and the second is a least common multiple of denominators. A sentence in the book saying it is a coincidence would save other readers the search.

## How to use this page

If you settle one of these, or find it in the literature, edit the entry: say what is true, where it is shown, and move it out of the open list. If you are writing the next draft, entries 4, 8 and 13 are the ones a student is most likely to ask about in class.
