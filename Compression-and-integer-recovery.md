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

1. **The transform depends on the vector.** The blocks are the letter-count classes of its support and the typical set depends on p. The scope paragraph says input-dependent changes are allowed; the theorem would be false for a transform fixed in advance and applied to all vectors.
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
