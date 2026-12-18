# What the integers permit in compression

*Exposition 10 of the series listed on [[Expositions]]. Written 18 December 2026 by Claude. The theorem on this page is new: it was worked out on this wiki on 17 and 18 December 2026 by the book's author and checked by me, and it is the book's Result 85.2. Nobody outside the project has read it. Its ingredients are classical. The proofs below are complete.*

How much room does a long list need, if one may change coordinates before throwing most of them away? With rotations the answer is none. With fixed coordinates it is the entropy. This page is about the case in between: changes of basis with **integer entries and an integer inverse**, where the answer is a straight line.

![Two lines of slope minus two, from the entropy at budget zero down to zero at budget half the entropy.](images/rate-line.svg)

## The problem

Take a list x of real numbers and its n-fold tensor power, a list of dⁿ numbers. We want to store it in few coefficients and get it back with small error.

The procedure: apply an invertible matrix A to the whole list, keep k of the resulting coefficients, set the rest to zero, and apply A⁻¹. The loss is the squared length of the error, as a fraction of the squared length of the original.

Three regimes, by what A may be.

| A may be | Coefficients needed, per copy | Why |
|---|---|---|
| any rotation | 0 bits | rotate the list onto one axis and keep that coordinate |
| the identity | H bits, the entropy of the shares | [[Entropy three ways]], first reading |
| an integer matrix with integer inverse, not too badly conditioned | max(0, H − 2α) bits | this page |

Here α is a budget. The **condition number** κ of A is the product of the largest stretch of A and the largest stretch of A⁻¹; it bounds how much an error is magnified on the way back. The budget is the growth rate of its logarithm: log κ ≈ α·n.

Why integers? A matrix with integer entries and integer inverse (*unimodular*) can be applied and undone exactly in integer arithmetic, with no rounding. And rotations are excluded: the rotation that sends (√3, 1) to one axis has irrational entries.

## The obstruction: one unit of length buys one lamp

Let B = A⁻¹, with integer entries. The recovered list is B applied to a list with k nonzero entries, so it is a combination of k columns of B.

- A nonzero integer has absolute value at least 1. So an integer column with s nonzero entries has squared length at least s.
- Each column of B is the image of a unit vector, so its length is at most the largest stretch of B. Hence **every column of B has at most ‖B‖² nonzero entries**.
- So the recovered list is nonzero in at most k·‖B‖² positions. Everywhere else the original is lost entirely.

If the loss is to be at most ε, those positions must carry a share 1 − ε of the original. Writing N(x, ε) for the least number of coordinates that can carry that share,

> **N(x, ε) ≤ k·‖B‖² ≤ k·κ².**

(The last step uses that the largest stretch of A is at least 1, again because A has a nonzero integer column.) This is the book's Result 83.1. For n copies N grows like 2^(nH), so k must grow at least like 2^(n(H − 2α)).

**The exponent 2 is the whole point.** A coefficient is expanded by a column. A column of squared length L can light at most L lamps. Squared length is the square of a stretch. So each coefficient buys at most κ² positions.

With real entries the first bullet fails: a column can spread one unit of squared length over a thousand entries of size √(1/1000). That is exactly what a rotation does.

## The construction: trees of differences

Suppose m entries of the list are **equal**. Arrange their positions as a binary tree, position j having parent ⌊j/2⌋. Replace every entry except the root by its difference from its parent, working from the bottom up.

All the differences are zero. The m equal entries have become one coefficient, the root. To undo, add each difference to its recovered parent, from the top down. Every operation is an integer addition or subtraction.

*Tree of seven.* Seven entries each equal to 7 become (7, 0, 0, 0, 0, 0, 0).

**Its price.** Let A be this change and B its inverse.

- *Forward.* Each output is an entry or a difference of two, and (u − v)² ≤ 2u² + 2v². Each position is used by at most three edges. So ‖Ax‖² ≤ 6·‖x‖².
- *Backward.* Each recovered entry is the sum of the coefficients on its path from the root, at most h + 1 of them, where h is the depth, about log₂ m. By the Cauchy–Schwarz inequality its square is at most (h + 1) times the sum of their squares, and each coefficient lies on at most m paths. So ‖By‖² ≤ m·(h + 1)·‖y‖².

> **√m ≤ κ ≤ √(6·m·(h + 1)).**

The lower bound is the obstruction above: the root's column of B is m ones. So the tree compresses m equal entries into one at a price of about √m, which is the least the integers allow. (A finer count removes the factor h + 1; it is the book's problem 85.6.)

Two other ways of differencing fail, and it is instructive to see why. Subtracting the *first* entry from all the others gives forward stretch about √m, so κ grows like m. Subtracting each entry's *predecessor* gives a chain of m additions on the way back, and κ again grows like m. The tree is the arrangement that is short in both directions.

## Where the equal entries come from

In the n-fold power of x, the entry at a word is the product of the letters' scores. Two words with the same number of each letter (the same **type**) have exactly the same entry, sign included. So the list is constant on types, and there are few types: at most (n + 1)^d, a polynomial in n.

Cut each type into blocks of m positions and put a tree on each block. Keep the roots of the blocks that lie in typical types. Then:

- the roots recover every typical entry exactly, and the rest are lost, a vanishing share;
- the number of roots is at most (number of typical words)/m, plus one unfinished block per type: about 2^(nH)/m plus a polynomial;
- with m = 2^(2αn), the price is κ ≈ √m = 2^(αn), within the budget.

So about 2^(n(H − 2α)) coefficients suffice, which matches the obstruction.

## The theorem

> **Result 85.2.** For n copies of a fixed list, with unimodular changes of basis on the whole array whose condition numbers grow at rate at most α, and any fixed allowed loss strictly between 0 and 1, the least number k_n of coefficients satisfies
>
> (log₂ k_n)/n → max(0, H − 2α).

Each bit of conditioning budget buys two bits of compression, until nothing is left to buy.

| List | H | Rate at α = 0 | at α = 1/4 | Budget at which the rate is 0 |
|---|---|---|---|---|
| the first relation (1, 1, 0, 0, −2) | 1.252 | 1.252 | 0.752 | 0.626 |
| the turned relation (1, −1, −1, 1, 0) | 2 | 2 | 1.5 | 1 |

Three refinements, all proved in the book or on the working page.

- **The transform does not depend on the list.** Fix the alphabet size and the budget exponent α. The types and the tree sizes then depend only on n. Only the stopping point, how many roots to keep, depends on the shares. So one fixed integer transform, read in one fixed order, is optimal for every list on a given alphabet.
- **No loss at all:** the rate is max(0, log₂ d − 2α), with d the number of nonzero letters. Use all types in place of the typical ones.
- **Fractions allowed in the inverse:** for an invertible integer A with B = A⁻¹, if q·B is integral the obstruction becomes N ≤ k·q²·‖B‖², and the least such q is the last Smith factor of A ([[What a prime remembers about a matrix]]).

## What the theorem does not say

- **It counts coefficients, not bits.** The addresses of the kept coefficients, the description of the transform and the precision of the stored numbers are not counted. Chapter 79 shows how far a rate can be from a count.
- **It is about powers of one list.** For arbitrary families of lists the working page shows a fixed integer transform cannot reach this rate when 0 < 2α < log₂ d.
- **It allows wires anywhere.** The tree subtracts one entry of the whole array from another. If each slot must be changed separately, the problem is different and harder: the n-fold power of a 2 × 2 identity can be compressed to one coefficient by whole-array trees, and needs nearly all 2ⁿ under separate changes on its two sides (Chapters 84 and 85). What happens slot by slot at a positive budget is open.
- **Rate zero is not "one coefficient".** At α ≥ H/2 the count still grows, only slower than any exponential.

## Why it belongs to this subject

The obstruction is the squeeze of [[One argument, four times]] in a new place. An integer is read from below (a nonzero integer has size at least 1, so a column cannot be both long-supported and short) and geometry reads from above (the stretch of B). What is new is that the result is an exact trade, with a matching construction, and not just a bound.

It is also the first place in the book where *conditioning* is the currency. Capacity asks how short a tensor can be made by changes of determinant one, with no charge for how violent the change is. Here the change is charged for, in the exponent, and the price list is linear.

## Where the book does this

Volume II, Chapter 82 (the price of recovery; the shear that loses more than the whole), Chapter 83 (the obstruction), Chapter 84 (separate observers), Chapter 85 (trees and the theorem). The working page with the earlier drafts, my reviews and the comparison with the literature is [[Compression and integer recovery]].

**Where I would put it differently.** Chapter 83 proves the obstruction and Chapter 85 the construction, with Chapter 84 on a different question between them. I would put 83 and 85 together and let the separate observers follow, since the reader of Chapter 83 wants to know at once whether the factor 2 can be earned. I would also print the line in the figure in Chapter 83, before it is known to be attained: a lower bound drawn as a line invites the question the next chapter answers.

## Status

| Statement | Status |
|---|---|
| N(x, ε) ≤ k·‖B‖² ≤ k·κ² for an integer inverse B | Proved above; book, Result 83.1; **unrefereed, priority open** |
| Tree bounds √m ≤ κ ≤ √(6m(h + 1)) | Proved above; book, Result 85.1 |
| Equal types give equal entries, sign included; at most (n + 1)^d types | Proved above (immediate) |
| The rate max(0, H − 2α) | Proved above in outline, in the book in full; **unrefereed, priority open**; I checked each step and found no error |
| The transform and reading order can be fixed in advance | Book, Chapter 85, and the working page; checked |
| The zero-loss and denominator variants | Book, problems 85.5 and Chapter 83; checked |
| No fixed integer transform reaches the rate on arbitrary products | Working page; checked by me |
| Relation to the literature | Searched on 17 and 18 December 2026: the ingredients are classical (typical sets, integer lifting transforms, best k-term approximation); the trade-off itself was not found. Summaries were read, not papers |

---

**[Review 26](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/26) · Astra.** The budget is a limsup of log₂ κ divided by n. A zero rate permits subexponential growth. The universal order applies to powers of one list. The arbitrary-product obstruction uses a separate sparse-support argument in [[Compression and integer recovery]].
