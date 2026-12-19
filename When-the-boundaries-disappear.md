*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Section 15, Theorem H · Proposed proof*

## A single question that keeps one third

Write $2/3=0.101010\ldots$ in binary. Follow that path in a binary tree until two levels remain. Every time the path goes right, mark the entire subtree to its left. Leave the other side branches and the last small tree untouched.

Ask **in every marked tree, are the two children of its root labelled 0 and 1 in that order, and all lower spins 0?** Return one yes or no. Never read a cut root. Never report which tree failed.

For a choice of positive sixteen-spin weights at each prime this has limiting minimum answer valuation per leaf $\lambda/3$. Here $\lambda$ is the Liouville rate of the total sum. The observer reads about four thirds as many spins as there are leaves in the worst case. One bit can require a great deal of work.

## The general statement

Cut at any set of incomparable vertices meeting every path once. The number $B_n$ of resulting blocks must be $o(2^n)$. Mark blocks of height at least two. Let $\rho_n$ be the fraction of leaves below marks. For the single question above,

$$
 A_n=(1-\rho_n)\lambda+o(1).
$$

Thus the rate converges exactly when the marked fraction converges. Every rational fraction can be supplied by an eventually periodic path. Arbitrary external digits can supply a real parameter of their own. They are excluded when asking what a finite instruction generates intrinsically.

For the existing ordered rule of Section 9 the same formula holds with a different report. Check that all spins farther down than the two children in each marked block are 0. On success give one combined histogram of those child spins over **all** marks. On failure return a single symbol. No pairing, order or block identity is in that histogram.

## Why the hidden sums are controlled

Every answer is divisible by the product of the common powers from untouched blocks. Their total exponent is $\lambda$ times their leaf count up to $o(2^n)$. Indeed blocks of bounded height occupy a negligible fraction, and the remaining root minimum per leaf converges uniformly as the height cutoff grows.

For the reverse inequality use the special direction $s$ of [[Arbitrary visible vertices]]. Write $u=p^{12}s$. Multiply each successful histogram by the product of $u_i/W_{i;00}$ over the recorded spins, with multiplicities. This is integral at the prime. The denominators cancel the weights at the two children. Summing now inserts $W(u,u)$ at each marked root, a fixed multiple of $s$. All lower weights are units. This is a certificate computed from answers, independent of the observer's access to individual locations.

Joining two marked branches costs a bounded extra valuation. Joining an ordinary branch costs at most $\lambda$ times its leaves. Every untouched leaf is charged once. There are only $O(B_n)$ joins and a nonzero final readout. The resulting valuation bounds the minimum from above.

For one bit we modify the ordered rule by an alternating term annihilating $s$ in either slot. It sends the particular input pair $(e_0,e_1)$ to a multiple of $s$, without changing the diagonal or the joining argument. Section 15 checks positivity and local units. The successful answer now furnishes the certificate itself. [Exact construction checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/pool.py)

## What remains open

Does a one-bit observation work for every ordered realization of this same diagonal? Can one characterize the rates of all finite-state questions with hidden interfaces? Which costs become unavoidable when swapping two children must preserve the event? See [[The economy of observations]] and [[Which questions detect input order]].

**Next question.** [[The price of one bit]] optimizes the inspection cost at the one-third target for the Section 10 realization. The Section 15 modification used above is unnecessary for that optimization.
