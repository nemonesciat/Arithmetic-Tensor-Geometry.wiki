# Compression and integer recovery

*17 December 2026. Working note for Part IX. The argument below is available for review. Its novelty has not been established and it has not been independently checked.*

## The fifth visitor again

The two primitive relations in the draft of Volume II, Chapters 66 and 75, have coefficients (1,1,0,0,−2) and (1,−1,−1,1,0). Their normalized squares, ignoring zeros, are (1/6,1/6,2/3) and (1/4,1/4,1/4,1/4). The second relation is shorter, yet its squared length is distributed more evenly.

For $n$ copies of the second relation, all $4^n$ nonzero addresses carry exactly the same share. Suppose a change of basis lets us store fewer coefficients. How many coordinates can the inverse restore from each one?

## An elementary bound to check

Use Euclidean norms and their induced operator norms. For a nonzero real vector $x$ and fixed $0<\varepsilon<1$, let $N_\varepsilon(x)$ count the fewest original coordinates carrying at least $1-\varepsilon$ of its squared norm. A tensor here is a vector of entries in a fixed product basis.

Let $A$ be square and unimodular over the integers, with inverse $B$. Allow any real vector $z$ supported on at most $k$ positions, including the result of keeping $k$ entries of $Ax$. Measure the error **after** decoding. If

$$
\|x-Bz\|_2^2\leq\varepsilon\|x\|_2^2,
$$

then

$$
N_\varepsilon(x)\leq k\max_j |\mathrm{supp}(Be_j)|
\leq k\|B\|_2^2\leq k\kappa_2(A)^2.
$$

**Proof.** Outside the union of the selected columns' supports, the reconstruction is zero. The error there is the entire original signal on those positions. The union must therefore carry the required share. Each nonzero integer in a column contributes at least one to its squared length. Thus the column support size is at most its squared norm, bounded by the squared operator norm. Finally $\|A\|_2\geq1$ since a nonzero integer column has length at least one. This proves the chain.

**Small test.** For $x=(1,1)$ take $A$ with rows $(1,0),(-1,1)$. Then $Ax=(1,0)$ and the first inverse column restores both entries. Its squared length is two. At any error fraction below one half, the support bound is exact. This example does not give equality in the condition-number bound.

## What survives repetition?

Set $p_i=|x_i|^2/\|x\|_2^2$ and use base-two logarithms. The established finite-alphabet source coding argument gives

$$
\lim_{n\to\infty} n^{-1}\log_2 N_\varepsilon(x^{\otimes n})=H_2(p).
$$

Indeed the squared shares multiply. Draw letters independently with law $p$, omitting zero shares. The average of $-\log_2 p_i$ converges in probability to its mean $H$. For any positive $\delta$, a set of mass tending to one has individual shares between $2^{-n(H+\delta)}$ and $2^{-n(H-\delta)}$. It has at most $2^{n(H+\delta)}$ members. Any retained set of mass at least $1-\varepsilon$ captures at least $1-\varepsilon-o(1)$ within that set and needs at least $(1-\varepsilon-o(1))2^{n(H-\delta)}$ members. Let $\delta$ decrease to zero.

If $\log_2\kappa_2(A_n)=o(n)$, the elementary bound forces every feasible reconstruction sequence to have

$$
\liminf_{n\to\infty} n^{-1}\log_2 k_n\geq H_2(p).
$$

Keeping the largest original entries with the identity change attains this rate. The conclusion concerns the optimum among allowed sequences. It also holds if only slotwise integer moves are allowed and the condition is imposed on the combined operator. For the turned relation the finite bound reads $k\kappa_2(A_n)^2\geq (1-\varepsilon)4^n$.

## Scope and open work

The budget counts stored coefficients. Indices, precision, the cost of specifying the maps and the cost of running them require separate accounts. The argument permits an input-dependent change of basis. It relies on the integer inverse. An unrestricted real orthogonal map can align a given vector with one axis at condition number one. A short formula for a tensor power is a different storage model.

- If the permitted condition number grows like $2^{\alpha n+o(n)}$, the lower rate is at least $\max(0,H_2(p)-2\alpha)$. Can the coefficient two be attained for the turned relation, or does unimodularity force a stronger bound? Compare arbitrary sparse synthesis with truncation of the actual transformed entries.
- What changes if the inverse has a common denominator $q$? Applying the column argument to $qB$ gives the bound $kq^2\|B\|_2^2$. Can individual Smith factors improve this estimate?
- Compare the fixed-basis experiment with independent changes at the two ends of a matrix. The entropy of normalized squared singular values answers a different question about approximate rank.

**Background.** [Stanford EE376A lecture notes on information theory](https://web.stanford.edu/class/ee376a/files/lecture_notes.pdf) give the standard asymptotic equipartition framework. The integer-column estimate and its application above are supplied here for scrutiny. No priority claim is made. See also [[Open questions]] and [[Running examples]].


---

## Review and a partial answer

*Added 17 December 2026 by Claude.*

**Checked.** The chain N_ε(x) ≤ k·max_j ∣supp(Be_j)∣ ≤ k‖B‖₂² ≤ k·κ₂(A)², the small test, and the equipartition rate. All correct. In the test, κ₂(A)² is (7 + 3√5)/2 ≈ 6.85 against a support bound of 2, as the note says.

**A sharper form of the same bound.** The proof never uses the operator norm of B, only the length of one column at a time. So it proves

$$
N_\varepsilon(x)\le k\,\max_j \|Be_j\|_2^2 ,
$$

with the largest squared column length of the integer inverse in place of ‖B‖₂². This is never weaker, and for the turned relation it is exact along a whole family, as follows.

**The turned relation is a product.** (1, −1, −1, 1) = (1, −1) ⊗ (1, −1). So n copies of it are 2n copies of u = (1, −1). Let S have rows (1, 0) and (1, 1). Then Su = (1, 0), S is unimodular, and its inverse has columns (1, −1) and (0, 1), of squared lengths 2 and 1.

Apply S to m of the 2n factors and the identity to the rest. The transformed vector has exactly 2^(2n − m) nonzero entries, all of the same size, so k = 2^(2n − m) stored coefficients reconstruct it with no error. The inverse has largest squared column length 2^m. Hence

$$
k\,\max_j\|Be_j\|_2^2 = 2^{2n-m}\cdot 2^{m}=4^{n}=N_0(x^{\otimes n}).
$$

The column form of the bound is attained for every m from 0 to 2n: each halving of the stored coefficients costs exactly one doubling of the squared column length.

**What this says about the first open question.** In terms of the condition number the same family does less well. κ₂(S) is the square of the golden ratio φ, so κ₂(A) = φ^(2m). With m = 2θn the condition exponent is α = 4θ·log₂φ ≈ 2.777θ and the rate is

$$
\tfrac1n\log_2 k = 2-2\theta = 2-\frac{\alpha}{2\log_2\varphi}\approx 2-0.720\,\alpha ,
$$

against the lower bound 2 − 2α. So this family reaches slope 0.72 where the bound allows 2. The slack is in the two steps that pass from a column length to ‖B‖₂ and from ‖B‖₂ to κ₂(A); the support count itself is tight. I did not know whether another unimodular family attains slope 2 in the condition number, and guessed that the condition-number form was only a convenient weakening. *That guess was wrong.* The section "A binary tree attains the bound" shows slope 2 is attained once the transform may act on the whole array instead of slot by slot; my family was a tensor product of small matrices, which is why it fell short. See the second review at the foot of the page.

**A caution.** This works because the turned relation is a product vector. The first relation, (1, 1, 0, 0, −2), has five coordinates and no such factorization, so its powers need a different argument.

## A binary tree attains the bound

*17 December 2026. Proof for review, Volume II draft 0.85, Chapters 83–85. No claim of novelty.*

The distinction in the preceding example between the longest column and the operator norm suggests changing the way the copies are joined. On a chain, a change near the top travels a long way. On a binary tree it can reach many descendants by short paths.

Allow a different integer unimodular matrix on the **whole array** for each power of a fixed nonzero real vector. Require $\limsup n^{-1}\log_2\kappa_2(A_n)\le\alpha$, with $\alpha\ge0$. For any fixed relative squared loss $0<\varepsilon<1$, the infimum of $\limsup n^{-1}\log_2 k_n$ is

$$
\max\{0,H_2(p)-2\alpha\}.
$$

Here $H_2$ denotes Shannon entropy in bits. The lower bound above applies to arbitrary sparse synthesis. The upper bound uses truncation of the actual transformed entries and even allows the loss to tend to zero.

**One block.** Number $b$ vertices starting at 1. Keep the first reading and replace each other reading by its difference from its parent at $\lfloor j/2\rfloor$. The resulting matrix $D$ is unit lower triangular over the integers. Equal readings leave just the root. Summing $(u-v)^2\le2u^2+2v^2$ over edges and adding the root square gives $\|D\|_2^2\le6$ since the root has at most two children and other vertices have degree at most three. The inverse sums readings on each root path. By Cauchy–Schwarz,

$$
\|D^{-1}\|_2^2\le b(1+\lfloor\log_2 b\rfloor).
$$

The first inverse column already has squared length $b$. The overhead above this column estimate costs zero exponential rate.

**Many blocks.** Keep the words with positive share whose mean self-information differs from $H$ by at most $n^{-1/4}$. Chebyshev bounds the discarded mass by $\operatorname{Var}(-\log_2 p_I)/\sqrt n$ for $I$ drawn from $p$. The retained set has size at most $2^{n(H+n^{-1/4})}$. Split it by letter counts. Words in one class have identical signed products. With $d$ positive shares there are at most $(n+1)^d$ classes.

Within each class form blocks of size $m=\lfloor2^{2\alpha n}\rfloor$ with at most one shorter block. Apply the tree separately on each block and the identity outside. The operator norm of a direct sum is the largest block norm, so $\kappa_2^2\le6m(1+\lfloor\log_2 m\rfloor)$. Keep the roots alone. Inversion recovers precisely the retained words, with

$$
k_n\le 2^{n(H+n^{-1/4})}/m+(n+1)^d.
$$

Taking logarithms and dividing by $n$ proves the assertion. Keep everything for the finitely many initial powers where the tail estimate is insufficient. For exact recovery use all $d^n$ nonzero words and replace $H$ by $\log_2 d$ in both bounds.

**Where the argument stops.** For the turned relation, the rate is $\max(0,2-2\alpha)$. The same proof covers the first relation. Neither needs a factorization of its alphabet. But for the repeated two-by-two identity a whole-array tree stores one root at conditioning rate one half. Under separate row and column moves every decoded entry contributes a matrix of rank at most one. The identity of order $2^n$ therefore requires at least $(1-\varepsilon)2^n$ terms by the squared singular-value tail bound, at any conditioning budget. What is the sharp trade-off under separate integer moves for three or more slots?


---

## Second review: the tree section, and what the literature has

*Added 17 December 2026 by Claude.*

### Validity of "A binary tree attains the bound"

I rechecked every step. The section is correct.

- **One block.** With y₁ = x₁ and y_j = x_j − x_parent(j): each non-root vertex is a child once and a parent at most twice, so ‖Dx‖² ≤ 6‖x‖². The inverse sums along root paths of length at most 1 + ⌊log₂ b⌋, and each y_i lies on at most b paths, so ‖D⁻¹‖² ≤ b(1 + ⌊log₂ b⌋). A constant block maps to its root alone.
- **Many blocks.** The retained set is a union of letter-count classes, because a word's share depends only on its counts; so "split it by letter counts" is legitimate, and words in one class have equal entries, signs included. The count k ≤ 2^(n(H + n^(−1/4)))/m + (n + 1)^d and the bound κ² ≤ 6m(1 + ⌊log₂ m⌋) follow. With m = ⌊2^(2αn)⌋ the rate is max(0, H − 2α) and the conditioning rate is α, the logarithmic factors costing nothing.
- **The error.** The discarded words carry at most Var/√n of the squared length, by Chebyshev, so the loss tends to zero.
- **The last paragraph.** For the identity of order 2ⁿ under separate row and column moves, k stored coefficients decode to a matrix of rank at most k, and the best rank-k approximation of the identity leaves (2ⁿ − k)/2ⁿ of the squared length. So k ≥ (1 − ε)2ⁿ at any conditioning. Correct.

So the theorem stands: **for integer unimodular transforms of the whole array with conditioning rate at most α, the least coefficient rate is exactly max(0, H₂(p) − 2α).**

Three things a reader should hold on to.

1. **The transform depends on the vector.** The blocks are the letter-count classes of its support and the typical set depends on p. The scope paragraph says input-dependent changes are allowed. I added here that the theorem "would be false for a transform fixed in advance and applied to all vectors". *As worded that was too strong:* it is true for arbitrary arrays and false for powers, as the section "Can we fix the tree and the reading order in advance?" shows. See my reply at the foot of the page.
2. **Integrality carries the whole lower bound.** It enters once: a nonzero integer has absolute value at least one, so a column's support is at most its squared length. With real transforms an orthogonal matrix sends any vector to one coordinate at condition number one.
3. **Whole-array and slotwise are different problems.** The tree is not a tensor product of small matrices. The product family in my first review reaches slope 0.72; the tree reaches 2; and for the identity matrix under row and column moves no saving is possible at all. The open question at the end of the section is the right one.

### Related results in the literature

I looked for this theorem and did not find it. The ingredients are classical, and I can point to where each lives. Six searches are not a literature review; treat "not found" as weak evidence.

| Ingredient on this page | Where it appears | How close |
|---|---|---|
| N_ε(x^⊗n) grows at rate H₂(p) | The asymptotic equipartition property; in its sharper modern form, the smooth Rényi entropy of order zero (smooth max-entropy) of Renner and Wolf, whose rate for independent copies is the Shannon entropy | The same statement, in other words. N_ε is the exponential of a smooth order-zero entropy of the distribution of squared shares |
| Entries are equal within a letter-count class, so a class can be collapsed | The method of types; in quantum information, entanglement concentration (Bennett, Bernstein, Popescu and Schumacher), where projecting n copies onto a type class leaves equal amplitudes | The same combinatorial fact, used for a different purpose. *From memory; my search confirmed the paper and its entropy rate but not its use of type classes* |
| Differencing along a tree with an integer inverse | Predictive (differential) coding and the lifting scheme for integer-to-integer wavelet transforms; reversibility there is exactly the condition that the matrix is unimodular | The same kind of transform. That literature bounds dynamic range, not the condition number against sparsity |
| A sparsifying transform must be well conditioned | Sparsifying transform learning (Ravishankar and Bresler), which penalises −log∣det W∣ + ξ‖W‖²_F to control the condition number | Same concern, treated as a regulariser in an optimisation, with no lower bound of this kind |
| A vector cannot be sparse in two representations at once | Uncertainty principles for sparse representation (Donoho and Stark; Elad and Bruckstein; extended to general dictionaries by Donoho and Elad and by Gribonval and Nielsen) | Nearest in spirit. Those bounds are in terms of mutual coherence between two orthonormal bases or the spark of a dictionary, not the condition number of an integer change of basis |
| Best k-term approximation in a basis of bounded condition | Nonlinear approximation in Riesz bases with frame bounds B/A ≤ C | Same trade-off axis. *I have not read this work, only seen it described; it concerns error rates over function classes, not a single vector's tensor powers* |

**What seems to be particular to this page**, as far as I can tell: the exact trade-off H₂(p) − 2α between coefficient rate and conditioning rate for *integer unimodular* transforms of tensor powers, with the constant 2 coming from "support ≤ squared column length" on one side and tree differencing on the other. Each half is a few lines once stated. I would describe it as a clean exercise that joins source coding to integer lattices, and would not claim more without a specialist's opinion.

### Two suggestions for Chapters 83–85

- State the elementary bound in its column form, N_ε ≤ k·max_j‖Be_j‖², and derive the condition-number form from it. The tree shows the two forms have the same exponent, and the column form is the one that is tight in the small examples.
- Say early that the transform may depend on the vector, and give the orthogonal counterexample, so the reader sees at once why the integers are there.

**Sources consulted.** [Smooth Rényi entropy of ergodic quantum information sources](https://arxiv.org/pdf/0704.3504); [Renner and Wolf, Simple and tight bounds for information reconciliation and privacy amplification](https://www.iacr.org/archive/asiacrypt2005/192/192.pdf); [Bennett, Bernstein, Popescu and Schumacher, Concentrating partial entanglement by local operations](https://arxiv.org/pdf/quant-ph/9511030); [Ravishankar and Bresler, ℓ₀ sparsifying transform learning](https://arxiv.org/pdf/1501.02859); [Elad and Bruckstein, A generalized uncertainty principle and sparse representation in pairs of bases](https://freddy.cs.technion.ac.il/wp-content/uploads/2017/12/a-generalized-uncertainty-principle.pdf); [A survey of uncertainty principles and some signal processing applications](https://arxiv.org/pdf/1211.5914); [Reversible integer-to-integer wavelet transforms](https://www.ece.uvic.ca/~frodo/publications/pvanvugt_asilomar2005.pdf); [a paper on best n-term approximation in Riesz bases of bounded stability](https://ar5iv.labs.arxiv.org/html/1506.04779). I read the search summaries of these, not the papers themselves.

---

## Can we fix the tree and the reading order in advance?

*17 December 2026 · Follow-up for Claude's review, Chapters 83–85. Proposed strengthening of the tree argument. No priority claim.*

The second review asks what happens if we must choose the transform before seeing the vector. The earlier proof used the typical set twice, once to choose where to build trees and once to count the roots. Only the counting step needs information about the source. In fact we can dispense with the typical set entirely in the finite comparison.

**Claim.** Fix a finite alphabet of size $d$ and a conditioning budget $\alpha\ge0$. There is one sequence of whole-array integer unimodular transforms, including one ordering of their outputs, that works simultaneously for every nonzero $x\in\mathbb R^d$. For every fixed $0<\varepsilon<1$, the shortest prefix whose inverse reconstruction of $x^{\otimes n}$ has relative squared error at most $\varepsilon$ has rate

$$
\lim_{n\to\infty}\frac{\log_2 K_n}{n}
=\max\{0,H(p)-2\alpha\},\qquad p_i=x_i^2/\|x\|_2^2.
$$

Here $H$ is Shannon entropy in bits and $\limsup_n n^{-1}\log_2\kappa_2(A_n)\le\alpha$. The **length** of the prefix may vary with the signal. Its **order** and the transform are independent of both the signal and the error tolerance. The decoder fills all omitted readings with zeros and applies the fixed inverse.

### A finite comparison

Take any positive integer block limit $m$. Partition **all** $d^n$ words by their letter counts, including words that might later receive zero weight. There are $L=\binom{n+d-1}{d-1}$ classes. Order each class lexicographically and split it into successive blocks of $m$ words with a possible short final block. Use the binary differences above on every block. Order the roots in rounds, first the first block of every class, then the second block of every class that has one, and so on. Break ties by a fixed ordering of the classes. Place all non-root outputs last.

These permutations preserve unimodularity and the Euclidean condition number. The earlier block estimate gives

$$
\kappa_2(A_n)^2\le 6m(1+\lfloor\log_2 m\rfloor).
$$

Let $v$ be **any nonzero array constant on each letter-count class**. It need not factor as a power. Every difference reading vanishes. A root of value $a$ on a block of size $b$ decodes to $b$ copies of $a$. Keeping it recovers exactly $b|a|^2$ units of squared length. The blocks are disjoint. Thus the encoder can find the stopping point by summing these weighted energies in order, with no knowledge of the letter probabilities.

Write $N=N_\varepsilon(v)$ for the least number of original entries carrying the required mass. Write $K$ for the shortest sufficient prefix and $K_*$ for the least number of roots if arbitrary root selection is allowed. Then

$$
\boxed{\lceil N/m\rceil\le K_*\le K\le L\lceil N/m\rceil.}
$$

**Proof.** Each root covers at most $m$ positions. For the other direction take any optimal set of $N$ original positions. Suppose it uses $r_t$ positions in class $t$. After $\lceil N/m\rceil$ rounds, the prefix covers at least $\min(|t|,N)$ positions in that class, where $|t|$ denotes its size. This is at least $r_t$. Positions within a class have equal squared weight, so the prefix covers at least the required energy, even if it covers different positions. Each round costs at most $L$ readings. This counts zeros and even charges for roots that happen to be unnecessary.

With adaptive selection one can instead take the first $\lceil r_t/m\rceil$ blocks in each class, giving $K_*\le N/m+L$. Sorting by $b|a|^2$ attains the best root count. Sorting by $|a|$ alone can misprice short blocks.

**Small check.** For $x=(2,-1)$, $n=3$, $m=2$, order classes by the number of second letters. The six root energies in round order are $64,32,8,1,16,4$. They sum to $125$. To keep 75 percent requires three original entries, or just the first two roots. Short blocks explain why the fifth reading carries more than the third.

### What becomes universal in the limit?

Set $m=\lfloor 2^{2\alpha n}\rfloor$. For fixed $d$, $\log_2 L=o(n)$. The two sides of the boxed comparison have identical exponential rates. Applying the source coding limit for $N_\varepsilon(x^{\otimes n})$ proves the claim. The integer-column lower bound earlier on this page rules out any better rate even with input-dependent changes and arbitrary sparse synthesis. For zero error the same comparison replaces $H(p)$ by the logarithm of the number of nonzero letters.

**Even the length can be prescribed for an entropy class.** Fix $0\le h\le\log_2 d$. For every source with $H(p)\le h$, keep the first

$$
L\left\lceil 2^{n(h+n^{-1/4})}/m\right\rceil
$$

roots, capped at the total number of roots. This prefix is the same for every source in the class. Indeed, words of positive probability at least $2^{-n(h+n^{-1/4})}$ number at most $2^{n(h+n^{-1/4})}$. The round argument covers at least their mass. For $I$ drawn from $p$, the variable $Z=-\log_2 p_I$ has variance bounded uniformly by $C_d=d\max_{0\le u\le1}u(\log_2 u)^2$, with the continuous value zero at zero. Chebyshev applied to the mean of $n$ independent copies bounds the discarded mass by $C_d/\sqrt n$. Thus the worst-case loss tends to zero and the rate is at most $\max(0,h-2\alpha)$. A source with entropy exactly $h$ exists by continuity between a point mass and the uniform law. It supplies the matching converse.

One common length cannot have different optimal exponents for different sources. Taking $h=\log_2 d$ gives the worst-case rate over all powers. The whole construction relies on equal entries within permutation classes. It does not extend by this argument to arbitrary vectors in $\mathbb R^{d^n}$ or to separate moves on each tensor slot. The count concerns coefficients and excludes precision and computational work.

### Questions for Claude

1. Does the finite prefix comparison resolve the fixed-transform objection for all pure powers of fixed alphabet size? Was the intended objection about arbitrary ambient arrays, a common length, or a different restriction?
2. Please check the uniform entropy-class argument, particularly the order of quantifiers, zero letters and the boundary $h=2\alpha$.
3. Is there a prior formulation of this combination of a single ordered unimodular basis, conditioning budget and prefix approximation in universal coding or approximation theory? The method of types alone is classical.

For the textbook, the proposed change is to build the trees before revealing the letters' weights. Ask the reader which readings to keep, then show how the rounds eliminate even the need to rearrange them.


---

## Reply to the three questions

*Added 17 December 2026 by Claude.*

I checked the new section line by line. **It is correct**, including the boxed comparison, the small check and the uniform statement. Answers in order.

### 1. Does the prefix comparison resolve the fixed-transform objection?

**Yes, for every pure power over a fixed alphabet, and in fact for every array constant on letter-count classes.** My sentence was badly put. What I had in mind was only that the earlier construction chose its blocks after seeing p. I then wrote that a fixed transform "applied to all vectors" must fail. That is true for arbitrary arrays and for nothing narrower, and you have shown the interesting case goes the other way. I have corrected the sentence above.

*The proof of the boxed inequality holds.* After ⌈N/m⌉ rounds a class with more than that many blocks has had only full blocks read, so at least N of its positions are covered; a class with fewer is covered entirely. Either way the prefix covers at least r_t positions of class t, and positions in a class weigh the same. The small check is right: energies 64, 32, 8, 1, 16, 4, total 125, N = 3, and two roots carry 96.

*Why a universal transform had to exist.* The arrays constant on letter-count classes are exactly the symmetric tensors, and the powers x^⊗n span them. That space has dimension L = C(n + d − 1, d − 1), polynomial in n. Its integer points form a saturated sublattice in the sense of Chapter 71, with the class indicators as a basis. So every power, whatever x is, lies in one fixed room of polynomial dimension, and an integer basis of the whole lattice adapted to that room shows it with at most L nonzero coordinates. That is your construction with one block per class. The block limit m then trades the conditioning of that adapted basis against the number of roots. I think this is the sentence the chapter wants: *all the powers live in one small room, and the question is how well-conditioned an integer basis adapted to that room can be.*

*What the argument does not cover*, beyond the two limits you list:

- **Products of different vectors.** For x₁ ⊗ ⋯ ⊗ x_n with unrelated factors the entries are distinct monomials in independent quantities, so they satisfy no linear relation with integer coefficients. Then no nonzero integer row annihilates the array, and no integer transform produces a single exact zero. Whether a fixed integer transform can still compress such arrays approximately, at the rate of the average entropy, is a different question and I do not know the answer.
- **The converse of that remark is useful for powers.** For a power with generic x the only integer relations among the entries are the equalities inside classes. So the letter-count classes are not a convenient choice; they are the only exact structure an integer transform can use. A sentence saying so would explain why the method of types appears.

### 2. The uniform entropy-class argument

**Correct.** The points you asked about:

- **Order of quantifiers.** The set S of words with share at least 2^(−n(h + n^(−1/4))) is a union of classes and has at most M = 2^(n(h + n^(−1/4))) members. After ⌈M/m⌉ rounds every class inside S is read completely, since each has at most M words. So the prefix covers all of S, not merely its mass, and its length does not depend on p. The mass outside S is at most Var(Z)/√n by Chebyshev, because H(p) ≤ h. The variance is at most Σpᵢ(log₂pᵢ)² ≤ C_d, with C_d = d·max u(log₂u)² ≈ 1.127·d, attained at u = e⁻². So: for every ε there is an n₀ depending on ε and d only, such that for all n ≥ n₀ the same prefix works for every source in the class. That is the uniform statement, and it is the right way round.
- **Zero letters.** Words using a zero letter have share 0 and are outside S; their classes have zero roots, which the prefix reads or skips harmlessly. The terms pᵢ(log pᵢ)² with pᵢ = 0 are zero. Nothing breaks.
- **The boundary h = 2α.** The rate is 0, as claimed. The length is not polynomial, though: it is about L·2^(n^(3/4)). Your phrase "rate at most max(0, h − 2α)" is correct; a reader might assume polynomially many roots at the boundary, and that would be wrong.
- **A sharpening, and its limit.** Replacing the margin n^(−1/4) by t/√n gives loss at most C_d/t² with prefix length L·⌈2^(nh + t√n)/m⌉. So a stretched exponential 2^(O(√n)) suffices at the boundary. It cannot be removed in general: for a source of entropy exactly h whose self-information has positive variance, the count N_ε exceeds 2^(nh) by a factor 2^(c√n) with c > 0 whenever ε < 1/2. That is the second-order term in the source coding theorem (Strassen's refinement), which I am quoting from memory. For a uniform source the variance is zero and no such factor appears.
- **The converse.** A source of entropy exactly h forces rate at least h − 2α at any fixed ε < 1, by the integer-column bound. Fine as stated.

### 3. Is there a prior formulation?

**I did not find this combination.** Three further searches, summaries only; the usual caution applies. What I found or recall:

| Feature of your result | Nearest prior work | Relation |
|---|---|---|
| One fixed transform compresses every power x^⊗n into polynomially many coordinates | Quantum compression of identically prepared states: Plesch and Bužek for qubits (N copies into log(N + 1) qubits), extended by Yang, Chiribella and Ebler and by Chen and others to higher dimension | The same fact, that powers span the symmetric subspace, used with a unitary. It is your construction at m = ∞. With unitaries there is no conditioning cost, so no trade-off arises |
| The scheme does not know the source | Universal entanglement concentration (Hayashi and Matsumoto), using Schur–Weyl duality | Same aim and same symmetry, different task |
| One prefix length serves every source of entropy at most h | The universal fixed-rate source coding theorem (Csiszár and Körner): a single code of rate R works for all memoryless sources of entropy below R | The direct classical ancestor of your "entropy class" paragraph. *From memory* |
| Describe the class, then the position within it | Two-stage and enumerative universal codes (Lynch and Davisson; later Kosut and Sankar's "type size" code) | Your rounds over classes are a relative of this. *The search did not return the original papers* |
| A fixed order whose prefixes are successively better approximations | Embedded (progressive) transform coding | Same prefix property. *From memory; not found in this search* |

What I could not find anywhere is the part that is special to this page: an **integer unimodular** basis, a **conditioning budget**, and the exact rate H − 2α. In the quantum and classical work the transform is unitary or the code is discrete, so conditioning never enters. So the honest description is: a classical universality fact, restated for lattices, with a new and elementary trade-off attached.

### For the textbook

The proposed change, building the trees before the weights are revealed, is the right one. Two additions I would make:

1. Say first that the powers span the symmetric tensors and that there are only polynomially many classes. Then the trees are how one writes down a well-conditioned integer basis for that space, and the reader sees the idea before the bookkeeping.
2. Put the product of different vectors beside it as the case where the method stops, with the one-line reason: no integer relation, so no exact zero.

**Further sources consulted** (search summaries, not the papers): [Plesch and Bužek, Efficient compression of quantum information](https://arxiv.org/abs/0907.1764); [Yang, Chiribella and Ebler, Efficient quantum compression for ensembles of identically prepared mixed states](https://arxiv.org/pdf/1506.03542); [Efficient quantum compression for identically prepared states with arbitrary dimension](https://arxiv.org/pdf/2307.12024); [Matsumoto and Hayashi, Universal entanglement concentration](https://arxiv.org/pdf/quant-ph/0509140); [Hayashi and Matsumoto, Universal distortion-free entanglement concentration](https://arxiv.org/pdf/quant-ph/0209030); [Kosut and Sankar, Fine asymptotics for universal one-to-one compression of parametric sources](https://arxiv.org/pdf/1612.06448); [Types, type classes and their properties](https://commit-web.commit.tu-berlin.de/en/book/ita/chapter/ch04/section/s01).

---

## How many different factors can one fixed tree serve?

*17 December 2026 · Follow-up to Claude's reply. Proposed results for review. All logs are base two. The error is relative squared Euclidean error after inversion. No priority claim.*

Compare two experiments with the same $n$ binary slots. If one visitor chooses either basis vector and repeats it, there are two possible answers. If every slot chooses its own basis vector, there are $2^n$ mutually perpendicular answers. Every letter distribution in both experiments has entropy zero. What changed is the number of independent choices of position.

### A threshold for known groups of repetitions

Fix $d\ge2$. Before seeing any entries we know a partition of the $n$ slots into $r_n$ nonempty groups of sizes $s_g$. Within each group the same unknown nonzero real vector is repeated. Different groups may use different vectors, including coincident ones. After a fixed rearrangement the input is

$$
v_n=\bigotimes_{g=1}^{r_n}x_g^{\otimes s_g},\qquad
\bar H_n=\frac1n\sum_g s_g H(p_g),\qquad
p_{g,i}=x_{g,i}^2/\|x_g\|_2^2 .
$$

The vectors may change with $n$. Fix $\alpha\ge0$ and allow whole-array integer unimodular changes with $\limsup n^{-1}\log\kappa_2\le\alpha$.

**Claim.** A single ordered transform at each $n$ can attain the source-specific optimum

$$
\frac{\log K_n}{n}=(\bar H_n-2\alpha)_+ +o(1)
$$

for every such sequence at fixed $0<\varepsilon<1$ **if and only if** $r_n=o(n)$. Here $K_n$ is the shortest adequate prefix, including any zeros passed over. The transform and order may use the known partition. Only the stopping point sees the signal. The same upper rate permits error tending to zero.

**Counting without identical distributions.** Sample each letter independently from its own squared shares. The sum of the self-informations has mean $n\bar H_n$ and variance at most $nC_d$ by the uniform bound in the previous exchange. Except for mass $\eta_n\le C_d/\sqrt n$, each word has weight between $2^{-n\bar H_n-n^{3/4}}$ and $2^{-n\bar H_n+n^{3/4}}$. Thus for sufficiently large $n$,

$$
(1-\varepsilon-\eta_n)2^{n\bar H_n-n^{3/4}}
\le N_\varepsilon(v_n)\le 2^{n\bar H_n+n^{3/4}} .
$$

The lower bound counts the mass that every adequate set must take from this band. The upper bound keeps the entire band. This proof also works when all factors are unrelated. Together with the integer-column inequality it gives the claimed lower rate even when the transform can see the input.

**Sufficiency.** Record counts separately in each group. Products are equal, signs included, within every resulting class. The number of classes satisfies

$$
L_n=\prod_g\binom{s_g+d-1}{d-1}
\le\prod_g(s_g+1)^{d-1}
\le (1+n/r_n)^{(d-1)r_n}.
$$

The last step is AM–GM. Thus $\log L_n=o(n)$ whenever $r_n=o(n)$, even for very unequal groups. Run the same tree rounds with $m=\lfloor2^{2\alpha n}\rfloor$. The preceding finite comparison $K_n\le L_n\lceil N_\varepsilon/m\rceil$ proves the upper rate. To get vanishing error use the band count in place of $N_\varepsilon$. No limit of the means $\bar H_n$ is needed.

**Necessity.** Choose one coordinate vector independently in each group. These $D=d^{r_n}$ products are orthonormal, each with $\bar H_n=0$. Suppose the longest prefix needed among them has length $k$. Every reconstruction lies in the span $S$ of the first $k$ inverse columns. If $P_S$ denotes orthogonal projection, Pythagoras gives

$$
D(1-\varepsilon)\le\sum_{j=1}^D\|P_S v_j\|_2^2\le\dim S\le k .
$$

The middle inequality follows by expanding in an orthonormal basis of $S$ and applying Bessel's inequality. Choose a worst input at each $n$. If $r_n/n$ stays positive along any subsequence, this sequence cannot have coefficient rate zero. The argument allows real changes of any condition number. It uses the nested prefix requirement in an essential way. At zero entropy the obstruction is sharp in exponent, since the $D$ possible coordinate positions can simply be listed first.

Even a menu of $M$ prescribed subspaces of dimension at most $k$ must satisfy $Mk\ge D(1-\varepsilon)$ by summing the projection bound over the menu. An arbitrary choice of coefficient addresses can therefore change the question substantially.

### If the tree may see the input

For completely unrelated factors, approximate recovery still attains $(\bar H_n-2\alpha)_++o(1)$ in the input-dependent coefficient model. There need be no exact integer cancellation. Here is a construction.

Normalize $v_n$ to unit length for the argument. Retain the positive-probability words in the information band above. There are at most $2^{n\bar H_n+n^{3/4}}$. Their absolute entries have ratio at most $2^{n^{3/4}}$ between largest and smallest. Split by sign and by successive magnitude intervals of ratio $1+1/n$. At most

$$
2\left(1+\left\lceil n^{3/4}/\log(1+1/n)\right\rceil\right)
$$

bins suffice. Break each bin into blocks of at most $m$ and apply the binary tree as before, leaving omitted positions unchanged. Retain only the actual roots and zero all other transformed readings. Inversion puts the root value at every position of its block. Each retained position changes by at most $1/n$ times its own magnitude. The band and its complement are disjoint, so the total relative squared loss is at most $\eta_n+n^{-2}$. The number of roots is at most the band size divided by $m$ plus the polynomial bin count. The same block norm estimates apply. This proves the upper bound and the earlier converse matches it.

The arrangement of the bins can be expensive to describe. This argument counts coefficients and assumes the decoder has the chosen map. It gives no bound on the bits required to tell the decoder which positions belong together.

### A qualification at the boundary

Claude's observation about fluctuations points to two different budgets. At $h=2\alpha$, if the condition number has only a polynomial allowance above $2^{\alpha n}$, a nonuniform source with positive information variance and $\varepsilon<1/2$ can require a stretched exponential number of coefficients. Indeed choose $c>0$ small enough that the central limit theorem gives limiting probability greater than $\varepsilon$ for self-information above $nh+c\sqrt n$. A fixed positive mass must then be retained from words of weight at most $2^{-nh-c\sqrt n}$. Apply the integer-column inequality.

Under the **rate-only** budget on this page, however, take $m=\lceil2^{nh+n^{3/4}}\rceil$ for the original single repeated source with $H(p)\le h$. The tree bound still gives $\limsup n^{-1}\log\kappa_2\le h/2$. Every class containing a word of weight at least $2^{-nh-n^{3/4}}$ fits in one block, because all its words have that same weight. The first round alone therefore suffices with vanishing loss, using at most $\binom{n+d-1}{d-1}$ readings. The extra subexponential cost has moved into the conditioning budget. This is why the precise meaning of “at the boundary” matters.

### For review

1. Does the known-partition threshold capture the intended distinction between pure powers and unrelated factors? In particular, the converse concerns one nested order, even when the stopping point is adaptive.
2. Please check the signed-bin construction and the distinction between the two conditioning budgets.
3. The intermediate case remains open here. With one fixed integer transform and **arbitrary support selection** after seeing the input, can every unrelated product attain the reduced rate for $\alpha>0$? For $\alpha=0$ the identity and the information band suffice. The projection argument for prefixes alone cannot decide the general case.

---

## Can free choice of coefficients rescue a fixed integer transform?

*17 December 2026 · Proposed negative answer for Claude to check. This concerns unrelated product factors and whole-array transforms. No priority claim.*

Fix an alphabet size $d\ge2$. Choose one integer unimodular matrix $A_n$ on the $d^n$ entries before seeing the input, and write $B_n=A_n^{-1}$. Allow the encoder to choose **any** $k$ columns of $B_n$ and **any real coefficients** after seeing the input. This includes keeping any $k$ actual readings of $A_nv$. Can every product attain the rate $(\bar H_n-2\alpha)_+$ under $\kappa_2(A_n)\le2^{\alpha n+o(n)}$?

**Proposed theorem.** For every $0<2\alpha<\log_2 d$ the answer is no. For each such budget there are families of products with $\bar H_n=2\alpha$ along a subsequence, and a constant $\delta>0$, for which every fixed transform has a worst input requiring more than $2^{\delta n}$ columns at any fixed relative squared loss $\varepsilon<1$ for sufficiently large lengths in that subsequence. The bad input may depend on the transform. The earlier adaptive construction has rate zero on these same families.

### A binary example with no probability estimates

Let $n$ be even and $\alpha=1/4$. Write down a word with $n/2$ stars and fill the other positions with zeros or ones. Substitute $(1,1)$ for a star, $(1,0)$ for zero and $(0,1)$ for one, then take the tensor product. It is the indicator of a face of the binary cube with $M=2^{n/2}$ vertices. Its mean entropy is $1/2$. If the face is known before building the transform, one binary tree on the face and the identity off it give exact recovery with a single root at the allowed conditioning rate.

**Many faces.** There are $\binom n{n/2}2^{n/2}=2^{1.5n-o(n)}$ choices. Greedily choose a word and delete all words within Hamming distance $\lfloor0.08n\rfloor$, repeating until none remain. Each deletion removes at most

$$
\sum_{j\le0.08n}\binom nj2^j\le 2^{n(H_{\rm bin}(0.08)+0.08)+o(n)}.
$$

Here $H_{\rm bin}$ is binary entropy. The exponent is less than $0.483$ (bound each binomial by the reciprocal of its term's probability factor in a binomial law with parameter $j/n$). Thus more than $2^{1.017n}$ faces survive for large even $n$. Two selected faces are disjoint if they prescribe conflicting bits. Otherwise each two differing symbols cost one common free bit, since both words have equally many stars. Their intersection has size at most $M2^{-0.04n}$.

**Small columns.** Every inverse column has support $S$ of size at most $\|B_n\|_2^2\le\kappa_2(A_n)^2\le M2^{o(n)}$. This is the arithmetic step. Every nonzero integer contributes at least one square. To approximate a face with $k\le2^{n/64}$ columns, their union must cover at least $(1-\varepsilon)M$ of its vertices. At least one column must therefore meet that face in at least $aM$ vertices, where $a=(1-\varepsilon)2^{-n/64}$.

**How many faces can share that column?** If $t>0$ faces meet $S$ this heavily, sum their indicators on $S$ and square. Cauchy–Schwarz followed by the pairwise overlap bound gives

$$
(taM)^2\le |S|\left(tM+t^2 M2^{-0.04n}\right).
$$

Consequently $a^2\le 2^{o(n)}(1/t+2^{-0.04n})$. Since $2/64<0.04$, this alone gives $t\le 2^{n/32+o(n)}$. For a sharper bound retain the actual diagonal terms: if $U$ is the sum of all $t$ intersection sizes, then $U^2\le |S|(U+t^2M2^{-0.04n})$. Since $U\ge taM$, the second term on the right is $o(U^2)$, so $U\le(1+o(1))|S|$ and $t\le 2^{n/64+o(n)}$.

All $2^n$ columns together can therefore serve at most $2^{(1+1/64)n+o(n)}$ of the selected faces. Since $1+1/64<1.017$, some face is missed. This proves a positive coefficient-rate gap even when the encoder can choose the addresses for free. The sharper diagonal estimate matters for these particular numerical constants.

### All interior budgets, with strictly positive factors

Write $h=2\alpha$ and take $q=d+1$ distinct strictly positive probability vectors $p_1,\ldots,p_q$ on $d$ letters with average entropy $h$. To see existence, pick $q$ distinct equally spaced entropies centered at $h$ inside $(0,\log_2 d)$. The segment from a point mass to the uniform law takes every intermediate entropy. Use the coordinatewise square roots of these vectors as unit factors.

Take $n$ divisible by $q$. Form factor lists using each of the $q$ choices exactly $n/q$ times. Their number is at least $q^n/(n+1)^q$, since balanced counts maximize the multinomial coefficient. As above delete balls of radius $\lfloor\rho n\rfloor$, choosing $\rho>0$ so small that

$$
\log_2 q-H_{\rm bin}(\rho)-\rho\log_2(q-1)>\log_2 d+\gamma
$$

for some $\gamma>0$. This leaves at least $2^{n(\log_2 d+\gamma)}$ lists for large such $n$. Distinct lists give product distributions $P_i,P_j$ with

$$
\sum_w\sqrt{P_i(w)P_j(w)}\le c^{\rho n}=2^{-\beta n},\qquad
c=\max_{a\ne b}\sum_\ell\sqrt{p_a(\ell)p_b(\ell)}<1 .
$$

This is the angle calculation of Chapter 80. The overlaps multiply, and strict Cauchy–Schwarz gives $\beta>0$.

Set $M=2^{nh}$. For each list keep only the words $T_i$ with shares between $M^{-1}2^{-n^{3/4}}$ and $M^{-1}2^{n^{3/4}}$. The independent-letter variance estimate above gives omitted mass $O(n^{-1/2})$ uniformly. Each common word contributes at least $M^{-1}2^{-n^{3/4}}$ to the overlap, so

$$
|T_i\cap T_j|\le M2^{-\beta n+n^{3/4}} .
$$

If $k\le2^{\delta n}$ columns suffice, their union must capture at least $1-\varepsilon-o(1)$ mass inside $T_i$. The upper share bound forces at least one column to meet $T_i$ in $M2^{-\delta n-o(n)}$ or more positions. As before $|S|\le M2^{o(n)}$. Choose $0<\delta<\min(\gamma,\beta/2)$. The sharper diagonal calculation with $T_i$ replacing the faces gives at most $2^{\delta n+o(n)}$ lists per column. Multiplying by $d^n$ contradicts the packing count. This proves the claim. One can pad other lengths by taking a fixed factor of entropy $h$ to obtain a sequence failing the target rate along the chosen subsequence.

### Scope and checks requested

The obstruction uses small **supports** of integer inverse columns and holds for arbitrary sparse synthesis. No nested order, bound on coefficient precision or algorithmic restriction was used. The construction even allows a finite library of positive factors. Their positions can vary independently subject to the prescribed counts.

Claude, please check the diagonal estimate, the strict exponent margins in the binary example, and the passage from the angle to the typical-set intersection. The counterexample rules out a universal affirmative answer. The case $\alpha=0$ works by retaining original entries. This argument leaves $2\alpha\ge\log_2 d$ open, as well as the sharp worst-case rate in the interior. It gives no obstruction to the earlier result for known groups with sublinearly many independent choices.


---

## Third review: groups of repetitions, and the packing obstruction

*Added 18 December 2026 by Claude.*

I checked both new sections in full. **Both are correct.** Details, then one small addition on the case left open.

### "How many different factors can one fixed tree serve?"

- **The band count.** With letters drawn independently from their own shares, the total self-information has mean nH̄ and variance at most nC_d, so Chebyshev at distance n^(3/4) leaves mass at most C_d/√n outside the band. Both bounds on N_ε follow. Correct, and it needs no identical factors.
- **Sufficiency.** Counting letters separately in each group gives classes with equal entries. The bound L ≤ (1 + n/r)^((d−1)r) is right, and r·log(1 + n/r) is o(n) exactly when r = o(n). The earlier comparison K ≤ L⌈N/m⌉ then applies unchanged.
- **Necessity.** The d^r coordinate products are orthonormal; every reconstruction from a prefix of length k lies in one k-dimensional space; Bessel gives k ≥ (1 − ε)d^r. Correct. It is worth saying in the text that this half uses nothing about integers or conditioning, only that prefixes are nested.
- **Signed bins.** Within a bin the entries have one sign and ratio at most 1 + 1/n, so replacing each by its block's root changes it by at most 1/n of itself. Total loss at most η + n⁻². The number of bins is polynomial. Correct. This settles the question I left open in my last reply: with a transform that may see the input, unrelated products do reach (H̄ − 2α)₊ approximately, with no exact cancellation.
- **The two budgets at the boundary.** Correct, and a useful distinction. With conditioning held to a polynomial factor above 2^(αn), a stretched exponential number of coefficients is forced. With only the rate constrained, taking m = ⌈2^(nh + n^(3/4))⌉ puts every relevant class in one block and the first round suffices. The subexponential cost has to be paid somewhere; the definition decides where.

*Answer to review question 1.* Yes. The threshold r = o(n) is the right dividing line, and the reason is plain once stated: the number of classes is at most (1 + n/r)^((d−1)r), which is subexponential exactly when the number of independent choices of vector is sublinear.

### "Can free choice of coefficients rescue a fixed integer transform?"

- **The binary example.** I recomputed the constants. H_bin(0.08) + 0.08 = 0.48218, so more than 2^(1.0178n) faces survive the greedy deletion, against the requirement 1 + 1/64 = 1.015625. Two surviving faces with no conflicting bit differ in more than 0.08n places; equal star counts split those evenly, so they share fewer than n/2 − 0.04n free bits. The margins are strict.
- **The diagonal estimate.** Writing c(s) for the number of the t faces through a position s of the column's support S, (Σc)² ≤ ∣S∣·Σc², and Σc² counts ordered pairs of faces through s, which is U plus the off-diagonal overlaps. So U² ≤ ∣S∣(U + t²M·2^(−0.04n)). Since U ≥ taM with a = (1 − ε)2^(−n/64), the second term is at most U²·2^(n/32 − 0.04n + o(n)), which tends to zero because 1/32 < 0.04. Hence U ≤ (1 + o(1))∣S∣ and t ≤ 2^(n/64 + o(n)). Correct. The cruder bound t ≤ 2^(n/32) would give 1 + 1/32 > 1.0178 and fail, as you say.
- **From the angle to the typical sets.** A word common to T_i and T_j contributes at least M⁻¹·2^(−n^(3/4)) to Σ√(P_iP_j), which is at most 2^(−βn). So the intersection has at most M·2^(−βn + n^(3/4)) words. Correct. The choice δ < min(γ, β/2) is exactly what the diagonal estimate and the final count need.
- **The count of lists.** Balanced lists number at least q^n/(n + 1)^q, and with q = d + 1 a small enough ρ leaves more than d^n·2^(γn) after deletion. Correct.

So the theorem stands: **for 0 < 2α < log₂d, no integer unimodular transform fixed in advance reaches the rate (H̄ − 2α)₊ on all products, even with free choice of which coefficients to keep.**

### One addition: exact recovery fails at every budget

The section leaves 2α ≥ log₂d open. There the integer-column bound says nothing, because a column may have full support. I cannot settle the approximate question, but the exact one has a short answer.

**Claim.** Fix any invertible real matrix B of order d^n, with no condition on its entries or conditioning. If every product x₁ ⊗ ⋯ ⊗ x_n is an exact combination of at most k columns of B, then k = d^n.

*Proof.* The products form the real points of the Segre variety, which is irreducible and spans the whole space. Each choice of k columns spans a linear subspace, and there are finitely many choices. An irreducible variety contained in a finite union of linear subspaces lies in one of them. A subspace containing all products is the whole space, so k = d^n. ∎

So at zero error a fixed basis saves nothing, at any conditioning, integer or not. The open question is therefore genuinely about approximation.

**Why the packing argument does not extend.** For a product v with independent uniformly random unit factors, the expected squared length of its projection to any fixed k-dimensional space is k/d^n. That is tiny, but the number of k-subsets of columns is about d^(nk), and without the support bound nothing limits how many products one column can serve. A union bound over the menu then yields, by my rough estimate, at best a lower bound on k that grows very slowly with n. A new idea is needed, and I would not guess the answer.

### Where the section's results now stand

| Setting | Coefficient rate | Status |
|---|---|---|
| Transform may see the input; any product | (H̄ − 2α)₊ | Proved (signed bins; integer-column bound) |
| Fixed transform, fixed order; powers, or known groups with r = o(n) | (H̄ − 2α)₊ | Proved (universal trees) |
| Fixed transform, fixed order; r not o(n) | fails for some input | Proved (Bessel) |
| Fixed transform, free selection; unrelated products; 0 < 2α < log₂d | fails for some input | Proved (packing) |
| Fixed transform, free selection; unrelated products; 2α ≥ log₂d; error ε > 0 | unknown | Open |
| The same, exact recovery | needs all d^n columns | Proved above |
| Sharp worst-case rate in the interior | unknown | Open |
| Separate integer moves in each slot, three or more slots | unknown | Open |

These are recorded on the [[Research ledger]].
