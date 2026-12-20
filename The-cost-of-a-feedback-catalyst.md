# The cost of a feedback catalyst

*[[Paper XII Comparing tensor powers under embeddings that preserve iteration]] · Sections 9–12 · [[Tensor feedback and time]]*

A catalyst here is a fixed factor on both sides of a comparison of tensor powers. The embedding can mix coordinates with that factor. We do not require a specified catalyst state to emerge unchanged.

## Four tests that decide comparison

Work over a characteristic-zero field with a common finite Galois splitting field. After splitting, take coordinates whose squares permute and whose mixed products vanish. Field symmetries permute the coordinates and commute with time. Allow additional directions whose products with everything are zero. These directions disappear in one step and cannot be removed by extending the field.

The field group and cyclic time group act together as $H$. For a nonempty active set $X$ let $K_X$ consist of all combined actions fixing every active coordinate. Write $a$ for active dimension, $d$ for total dimension and $b$ for the flag that some directions are discarded.

Under the paper's subexponential parallel overhead the source $A$ with active set $X$ can be simulated by the target $B$ with active set $Y$ exactly when

$$
a_A\le a_B,\quad d_A\le d_B,\quad b_A\le b_B,\quad K_Y\subseteq K_X.
$$

The proof uses long tuples containing all letters. Their stabilizer is exactly the kernel, and eventually at least half the tuples have this property. A target orbit can then supply any requested source orbit by equivariant labelling. The discarded spaces are handled by a separate linear injection.

Only the two dimensions arise by restricting nonnegative real spectral points. For instance two active coordinates and one discarded coordinate pass both dimension tests against three fixed active coordinates. The discarded direction cannot go anywhere because no nonzero target vector squares to zero.

## Why the symmetries must be measured together

Let two cyclic groups of order three act on three letters by $i\mapsto i+u+v$ or $i\mapsto i+u-v$ modulo three. Either factor alone acts faithfully in both cases. The combined action $(1,1)$ fixes everything only in the second rule. Questions asking which combined actions are trivial reconstruct the kernel. Along with the dimensions and flag this determines asymptotic comparison, though different cycle lists may still agree.

## Minimum dimension

If either dimension inequality fails, no fixed catalyst of this class helps. Otherwise among catalysts with a nonempty active part, the minimum is

$$
\min_{J\le H,\ K_Y\cap J\subseteq K_X}[H:J]+\mathbf{1}_{b_A>b_B}.
$$

An optimal active part consists of one coset orbit $H/J$. For a given multi-orbit catalyst with point stabilizers $H_c$, check each inclusion-minimal intersection $K_Y\cap H_c$ for containment in $K_X$. A smaller intersection can supply a larger one. This is why checking the kernel of the catalyst alone can give a wrong answer. A purely zero-product catalyst would erase both products and is excluded.

For periods $p,t$ with sizes permitting comparison, take the product of the full prime powers in $p$ whose exponents exceed those in $t$. This is the smallest cycle size $q$ satisfying $p\mid\mathrm{lcm}(t,q)$. For a twelve-cycle against two six-cycles it is four. A two-cycle adds no period to six.

## A limit of catalysis

The three binary rules in Section 6 remain incomparable with any catalyst above. After splitting, a largest simple component must embed into another component of equal size. Its nonzero matrix rectangles retain the original cross-ratio maximum raised to the power under comparison. The three maxima are different. See [the proof and scope](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xii-embeddings.pdf#page=11) and [finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/catalysts.py).

**Open.** Find a complete test for genuinely mixed products without assuming permutation dynamics on the active part after splitting.
