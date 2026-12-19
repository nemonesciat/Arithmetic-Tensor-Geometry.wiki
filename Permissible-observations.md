*Research programme · [[Arithmetic Renormalization]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]]*

> **Which properties of a tensor survive when an observer is permitted to distinguish some configurations and required to sum over the rest?**

Suppose two observers both return one bit. The first reports whether the root spin belongs to a fixed list. The second reports whether every spin in the tree equals 1. In the positive binary model of Paper IV the first retains the full Liouville rate. The second gives rate zero. That single distinguished configuration has weight prime to $p$.

The difference is what it takes to answer each question. The second question reads the entire tree. A restriction on the number of possible answers alone cannot express locality.

## Ways in

- [[Volume III project one]] and [[The price of one bit]] turn the observation programme into an optimization problem with three matching bounds.

- [[Properties of tensors and questions]] gives the survey and priorities. [[A language for observations]] defines the operations. [[The economy of observations]] studies prices and interactions.
- [[When the boundaries disappear]] shows how one bit can preserve any rational fraction with a suitable tensor.

- [[Which questions preserve transcendence]] gives a decision rule for repeated questions with visible interfaces. A random path supplies the coefficient of the surviving Liouville number.
- [[Which questions detect input order]] tests whether two tensors agreeing on identical inputs can give different answer weights.
- [[Tensor Space observation experiments]] gives four small scenes with predictions and exact checks.

## Define the experiment before the invariant

Fix local integer weights, boundary conditions and a prime. At height $n$ let $\Omega_n$ be the spin assignments, $w_n(x)$ the product of their local weights and $\pi_n$ a predetermined observation. Define

$$
 Z_n(y)=\sum_{x:\pi_n(x)=y} w_n(x),\qquad
 A_n(\pi_n)=\frac{1}{2^n}\min_{y\in\pi_n(\Omega_n)}v_p(Z_n(y)).
$$

Here $2^n$ counts leaves of a binary tree. Local colours are already summed in $w_n$. If $\pi$ is a function of $\sigma$, each $\pi$ sector is a union of $\sigma$ sectors. Divisibility survives addition, so $A_n(\pi)\ge A_n(\sigma)$. The constant observation gives the total partition function. Revealing all spins gives zero in our unit-weight model.

An observation is permissible **relative to a specified experiment**. The following choices lead to different mathematics.

| Allowed observation | What the budget counts | What is known |
|---|---|---|
| Complete descendant subtrees are summed below a cut | Number of block roots | [[How much microscopic information can survive]] gives the entire limiting region. |
| A predetermined set of vertices is read | Number and locations of spins read | [[Arbitrary visible vertices]] gives a full-rate threshold for one ordered realization. |
| Any function of those spins is reported | Input locations and output alphabet separately | Reading sublinearly many spins still preserves the full rate by monotonicity. Necessity fails if one may ignore the inputs. |
| Only the size of the output alphabet is limited | Number of labels or its logarithm | The one-bit example permits both extremes. |

In particular, an exact observation of a chosen set reports the actual spin values there. A signed linear combination used to prove a bound is a mathematical test of divisibility, outside the list of physical observations.

## Three different meanings of survival

1. **Full recovery.** Does the observed rate equal the rate of the total sum in the limit?
2. **Arithmetic type.** Does a limit exist, and is it rational, algebraic irrational, or transcendental?
3. **Distinguishability.** Can two ordered tensors with the same full partition functions be distinguished under the permitted observations?

[[Same visibility different arithmetic]] answers all three questions for two particular placements. The placement that retains a Liouville number recovers only half the full rate. The other gives a rational number. The same experiment also distinguishes two ordered tensors that agree on every equal-input contraction.

## A programme of tests

For a fixed family of permitted observations, define the attainable set of limiting pairs (budget per leaf, arithmetic rate). Its upper and lower boundaries are two functions of the budget. The convex hull in Paper IV is specific to subtree cuts. The arbitrary-vertex region remains to be determined.

- **Geometry.** Theorem F covers fixed slabs with visible boundaries. Does a bound on connected hidden regions suffice without aligned boundaries under a fixed finite rule? Without a rule, frequencies of different regions can themselves supply arbitrary real constants.
- **Universality.** Which tensors admit a converse to the sparse observation theorem? Does the original ordered realization of Paper IV do so without the alternating term?
- **Economy.** Can three spins with binary interactions realize the phenomenon? [[Three binary spins at two]] narrows the dyadic search.
- **Beyond trees.** On a graph with cycles, what extra boundary information replaces independent subtree counts? Compare [[Which boundary data survive every gluing]].

When testing a new example, state whether the observer is local, whether locations are chosen before seeing spins, whether the placement rule has a fixed finite description, and which of the three conclusions is sought. This prevents an externally specified real number from being mistaken for an intrinsic arithmetic property of a tensor.
