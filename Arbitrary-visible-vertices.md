*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Proposition 1 and Theorem D*

Let $V_n$ be any predetermined set of vertices of the full binary tree with $2^n$ leaves. Observe the spins at exactly those vertices and sum everything else. Write $A_n(V_n)$ for the common divisibility exponent per leaf among the resulting sector counts.

**Theorem for the modified sixteen-spin model.**

$$
 A_n(V_n)\to\lambda\quad\Longleftrightarrow\quad |V_n|=o(2^n).
$$

There is no connectivity, layer or subtree condition on $V_n$. The conclusion concerns equality with the full Liouville rate. [[Same visibility different arithmetic]] shows why smaller rates need their own classification.

## The direction that works for many tensors

Suppose the minimum $m_h$ of the root-conditioned valuations and the valuation of the total have the same limit $\lambda$ after division by $2^h$. Fix a block height $h$. At most $|V_n|$ of the $2^{n-h}$ blocks contain a visible vertex. Each untouched block contributes a factor divisible by $p^{m_h}$ even if its root is later summed.

$$
 (2^{-h}-|V_n|/2^n)_+m_h\le A_n(V_n)\le 2^{-n}v_p(Z_n).
$$

First send $n$ to infinity with $|V_n|/2^n\to0$, then send $h$ to infinity. Every such sequence preserves the full rate. The argument applies to both ordered tensors in Paper IV.

## Why the converse needs a construction

Choose the ordered realization in Section 9. An alternating bilinear term vanishes on equal inputs. Thus it leaves the ordinary iteration unchanged. On unequal inputs it permits the sixteenth auxiliary coordinate to propagate up a branch. The proof pays for three operations.

1. At one visible vertex of fixed height $h$, take a linear combination of the sectors that produces a pure sixteenth-coordinate vector. The coefficients can be made integral at $p$ at a fixed valuation cost because every conditional count is positive.
2. Whenever that vector meets an ordinary subtree containing $s$ leaves, its scalar exponent increases by at most $\lambda s-31$. This is the saving computed from the column sums in Section 9.
3. When two selected branches meet, they stay in the same one-dimensional space at a fixed cost. Reading the final sum also costs a constant.

If $|V_n|\ge\epsilon 2^n$ along a subsequence, some fixed height has a positive fraction of $2^n$ visible vertices along a further subsequence. Select one per occupied block extending a fixed $D$ levels higher. There are still a positive fraction, and each has $D$ saving steps before a meeting is possible. Choose $D$ large enough to pay all three costs with a strict surplus per selection. This gives a weighted sum with a fixed deficit per leaf. Since the weights are integral at the prime, the common sector exponent can only be smaller or equal.

The proof uses a signed combination to certify an upper bound. The observer need only read the selected spins as part of the given mask. No negative physical weights or additional measurements are used.

**What remains open.** Does the necessity direction hold for the original tensor without the alternating term? What is the best possible gap at fixed positive density? Can one prove a criterion from the tensor alone that avoids choosing a special realization?
