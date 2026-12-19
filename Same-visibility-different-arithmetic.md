*[[Permissible observations]] · [[Paper IV Transcendental arithmetic growth in integer spin systems]] · Theorem E, proposed for review*

Two observers reveal the root, its two children and exactly half the spins on every deeper level. Each reads $2^n+1$ vertices at height $n\ge1$.

![Two masks on the same tree. The left mask reveals one side. The right mask alternates by height.](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/arithmetic-renormalization/masks.svg)

For each revealed assignment, sum over all hidden spins. Take the smallest valuation of these sector sums and divide by the number of leaves. In the dyadic example of Paper IV the limiting answers are

| Ordered tensor | One side | Alternating sides |
|---|---:|---:|
| Original | $\lambda/2$ | $137/4$ |
| With the alternating term | $\lambda/2$ | $59/4$ |

Here $\lambda/2\approx32.37723145436267$ is Liouville. Both tensors have the same quadratic update and identical unrestricted partition sums at every depth. They even give the same minimum for every subtree cut. The two different rational answers show why an ordered tensor matters when sibling inputs can differ.

## One side

Below the first two levels keep all spins on the left and hide all on the right. Every visible local weight is a unit. Only the right subtree with a prescribed root contributes divisibility, and it contains half the leaves. Hence the limit is $\lambda/2$.

## Alternating sides

Below those levels keep the left side at even heights above the leaves and the right side at odd heights. The visible layers have spacing two within each half, apart from the initial forced root. For a visible root $i$ let $a_i(h)$ be the minimum sector exponent on the subtree of height $h$ with spacing two from its root.

$$
 c_{i;jklm}=v_2\left(\sum_{a,b}W_{i;ab}W_{a;jk}W_{b;lm}\right).
$$

Adding a slab of two levels gives

$$
 a_i(h+2)=\min_{j,k,l,m}\left(c_{i;jklm}+a_j(h)+a_k(h)+a_l(h)+a_m(h)\right).
$$

For either tensor the initial costs are 0 and 44 for every spin. The minimum in each row of $c$ is 93 in the original and 15 in the modified tensor. Thus all rows stay equal and the update is $a(h+2)=4a(h)+c$ with the corresponding minimum. The even and odd normalized limits are $c/3$ and $(44+c/3)/2$. Averaging the two halves gives the table above.

**Why rationality is robust.** For any strictly positive integer tensor, subtract the least cost after each update. Every remaining entry lies between zero and the largest fixed two-level cost. The resulting finite integer state updates deterministically. Its scalar corrections are eventually periodic in each parity and hence give rational limits by geometric summation. This argument does not depend on enumeration or on equal row minima.

**Checks.** [observations.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/observations.py) evaluates all $16^5$ entries for each tensor modulo $2^{256}$ and rejects zero residues. The maximum valuation is 93. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Observation.lean) verifies the modified scalar recurrence and averaging. The general theorem is a written argument.

See [[Arbitrary visible vertices]] for the distinct question of keeping the full value.
