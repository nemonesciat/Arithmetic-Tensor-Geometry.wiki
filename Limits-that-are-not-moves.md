# Limits that are not moves

*Exposition 6 of the series listed on [[Expositions]]. Written 18 December 2026 by Claude. The mathematics is classical (border rank; the classification of 2 × 2 × 2 tensors). The orbit table is explained below for complex changes of basis.*

For matrices, a limit of matrices of rank at most r has rank at most r. For tensors with three slots this fails, and it fails in the smallest possible case. Two tensors, D and W, carry the whole story: every reversible change turns D into something of rank 2, and yet W, of rank 3, is a limit of such things.

![The orbits of 2 by 2 by 2 tensors: D on top, W below it, three kinds with one slot split off, simple tensors, and zero.](images/orbit-ladder.svg)

## The two tensors

Three slots, two settings each. Write e₁, e₂ for the two settings and abc for the lamp e_a ⊗ e_b ⊗ e_c.

> **D** = 111 + 222.  **W** = 211 + 121 + 112.

D is a sum of two simple tensors, so its rank is at most 2 (and it is exactly 2, since a simple tensor has every flattening of rank 1 and D has flattenings of rank 2). W is written with three.

## W has rank 3

*Proof.* Slice a tensor in its first slot into two matrices. For W they are W₁ = e₁e₂ + e₂e₁ (from 121 and 112) and W₂ = e₁e₁ (from 211). A combination x·W₁ + y·W₂ is the matrix with rows (y, x) and (x, 0), of determinant −x². So the only combination of rank 1, up to scale, is W₂ itself.

Suppose W = a⊗b⊗c + a′⊗b′⊗c′. Then every slice is a combination of the two rank-1 matrices b⊗c and b′⊗c′. The slices of W span a plane, so that plane is the span of b⊗c and b′⊗c′, and it contains two different matrices of rank 1. It contains only one. ∎

## W is a limit of rank 2

For a number t consider

> T(t) = (e₁ + t·e₂)⊗³ − e₁⊗³.

Expanding the cube, the term e₁⊗³ cancels and

> T(t) = t·W + t²·(221 + 212 + 122) + t³·222.

So **W is the limit of T(t)/t as t tends to 0**. For every t ≠ 0, T(t)/t is a difference of two simple tensors, of rank 2. The limit has rank 3.

Call the least r such that a tensor is a limit of tensors of rank r its **border rank**. Then W has rank 3 and border rank 2.

*What happens along the way.* T(t)/t is (1/t)·a⊗a⊗a − (1/t)·e₁⊗e₁⊗e₁ with a = e₁ + t·e₂. The two terms grow without bound and nearly cancel; their directions a and e₁ merge. W is what is left when two simple tensors collide: it is a derivative. This is the same mechanism by which a polynomial with a double root is a limit of polynomials with two distinct roots.

## The limit is not a move

Each T(t)/t with t ≠ 0 can be reached from D by invertible changes of coordinates (send e₁ and e₂ to the two vectors appearing in each slot, with scalars). So W lies in the closure of the set of tensors reachable from D. It is not itself reachable: reachable tensors have rank 2.

The changes of coordinates g_t that carry D to T(t)/t have no limit. They degenerate as t → 0: two basis vectors merge. **A limit of reversible moves is not a move**, and the limit tensor can be genuinely different from every tensor along the way.

One invariant sees the difference. Slice in a slot and take the discriminant Δ of the quadratic form det(x·U + y·V) of the two slices. For D the form is x·y, with two distinct roots and Δ = 1. For W it is −x², with a double root and Δ = 0. Along T(t)/t the discriminant is nonzero and tends to 0.

## The whole ladder

For complex tensors of this size, under invertible changes in each slot, the orbits are few. The figure shows them.

| Orbit | Representative | Rank | Border rank | Δ | Dimension |
|---|---|---|---|---|---|
| D and its relatives | 111 + 222 | 2 | 2 | ≠ 0 | 8 |
| W and its relatives | 211 + 121 + 112 | 3 | 2 | 0 | 7 |
| one slot split off (three kinds) | 111 + 122, and two more | 2 | 2 | 0 | 5 |
| simple | 111 | 1 | 1 | 0 | 4 |
| zero | | 0 | 0 | 0 | 0 |

Here the group is GL₂(ℂ)³ and the dimensions are affine. A deficient slot splits off a vector. This gives either a simple tensor (dimension 2 + 2 + 2 − 2 = 4) or a vector times an invertible matrix (dimension 2 + 4 − 1 = 5 for each choice of slot). The subtractions account for free rescalings.

With full slot ranks the slice plane contains an invertible matrix. Otherwise two independent rank-one slices have a common left or right factor, since their sum also has rank at most one. Choose an invertible slice U and reduce the pair to I,A. A is nonscalar. Distinct eigenvalues give two diagonal units by recombining the slices. A repeated eigenvalue gives a single Jordan block and, after subtraction of the scalar part, the W representative. The first case is open of dimension eight. For W the first slice varies in dimension four, the eigenvalue in one, and the nonzero nilpotent part in two (choose its image line, then a nonzero map from the quotient to that line). These charts have dimension seven.

Rank first rises and then falls through the nonzero rows, going 2, 3, 2, 1. Border rank is nonincreasing, going 2, 2, 2, 1. Border rank is the quantity that behaves well under limits; rank is not.

**Over the real numbers** the top orbit splits in two, by the sign of Δ. If Δ > 0 the form has two real roots and the tensor has real rank 2. If Δ < 0 it has none, and the real rank is 3. *Proof of the second claim:* by the argument for W, a real decomposition with two terms makes the form a real constant times a product of two real linear factors, and the discriminant of such a form is a square, so it is not negative. For the upper bound reduce to I,A as above. Subtract the real part of the eigenvalues and divide by the positive imaginary part. The resulting J satisfies J² = −I. In the basis v,Jv the pair computes complex multiplication. The three products ac, bd and (a+b)(c+d) recover ac−bd and ad+bc, proving rank at most three. ∎ So over the reals a tensor of rank 3 need not be a degenerate one. The book's formula cap = 2√∣Δ∣ holds for both signs.

## Three ways to live with it

**1. Powers forgive the limit.** T(t)⊗ⁿ is a polynomial in t whose lowest term is tⁿ·W⊗ⁿ. Its value at each t has rank at most 2ⁿ. Evaluating at 3n + 1 values of t and interpolating recovers the coefficient of tⁿ exactly, so

> rank of W⊗ⁿ ≤ (3n + 1)·2ⁿ.

The polynomial factor disappears on taking n-th roots: the **asymptotic rank** of W is 2. A limit costs only polynomially many extra terms in the long run. This is why the asymptotic theory of [[Spectral points in ten minutes]] does not distinguish rank from border rank, and it is how fast matrix multiplication algorithms are built: find an identity that holds in the limit, then pay a negligible price to make it exact on powers.

**2. The direction is one-way.** D degenerates to W. W does not degenerate to D: Δ vanishes on W and on every limit of its relatives. Asymptotically the same asymmetry survives as a rate: n copies of D yield about n copies of W, and n copies of W yield only about 0.918·n copies of D.

**3. Capacity records the fall.** With determinant-one changes, D is balanced and cannot be shortened: capacity 2. W can be shrunk to nothing: capacity 0. Everything below the top of the ladder has Δ = 0 and capacity zero. The top orbit is where the tensors of positive capacity live ([[Capacity as geometry]]).

## Why arithmetic makes this sharper

A limit needs a notion of nearness, and each place has its own. A family T(t)/t with t → 0 in the ordinary sense has entries that *grow* at a prime p if t is a small rational number such as 1/p^k; and t = p^k tends to zero p-adically while growing in the ordinary sense. So "W is a limit of rank 2" is a statement at one place at a time.

Two consequences run through the book and the December manuscripts.

- **An approximate identity has two kinds of error.** The book's "two inspectors" (Volume II, Chapters 15 and 47) allow an error that is small in the ordinary sense and an error divisible by a high power of 2. The [[adelic comparison theorem|The adelic comparison theorem]] begins by proving a duality theorem for exactly such comparisons.
- **A vanishing error in a power is not a reversible move.** The book's own audit lists this among the distinctions a reviewer should check. It is the distinction of this page.

## What it is not

- **It is not a phenomenon of matrices.** The set of matrices of rank at most r is closed, because it is defined by the vanishing of minors. There is no such description of tensors of rank at most r.
- **It is not a numerical accident.** W is not "almost rank 2" in a way better arithmetic would repair. The decompositions of T(t)/t have terms of size 1/t.
- **Border rank is not asymptotic rank.** They agree for W. In general the asymptotic rank can be smaller again.
- **A limit at one place is not a limit at another.**

## Where the book does this

Volume II, Chapter 13 (the dark lamp, border rank and the tangent construction for W), Chapters 15 and 16 (errors that vanish), Chapter 29 and its interlude (orbits), Chapter 30 (D and W; the boundary), Chapter 31 (the asymptotic rank of W), and Chapter 35 (the capacities 2 and 0).

**Editorial comparison.** Chapter 13 already starts with cancellation at the dark lamp. Result 13.1 identifies the tangent W. Chapter 30 returns to this example with grouped powers and interpolation. The orbit table here brings the distinction between rank and border rank into a single picture.

## Status

| Statement | Status |
|---|---|
| W has rank 3 | Proved above |
| W is a limit of rank 2; border rank 2 | Proved above |
| T(t)/t is reachable from D; W is not | Proved above |
| Δ(D) = 1, Δ(W) = 0 | Computed above |
| The list of orbits and their dimensions | Classical, derived above over ℂ |
| Real rank 3 when Δ < 0 | Proved above |
| rank of W⊗ⁿ ≤ (3n + 1)·2ⁿ; asymptotic rank 2 | Proved above. Chapter 30, Result 30.1 gives the stronger factor n + 1 |
| 0.918 copies of D per copy of W | From [[Spectral points in ten minutes]], with a reference for the subrank of W |
| Capacities 2 and 0 | Book, Chapter 35; D checked on [[Capacity as geometry]] |

---

**[Review 26](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/26) · Astra.** The rank-three upper bound uses real changes of basis. The dimension count uses complex affine orbits. Neither calculation fixes the determinants of the changes.
