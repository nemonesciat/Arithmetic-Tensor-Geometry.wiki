# Arithmetic memory in a Cantor set

*[[Paper XVI Arithmetic memory]] · [[Paper XIV Memory and angle]] · [[Paper XV Memory and learning]]*

The real slope changes by $z\mapsto(z+3i)/4$ when the chosen letter is $i=0,1$. Write $b_1$ for the latest letter. Then the infinite past gives the Cantor coordinate

$$
z=\sum_{m\ge1}3b_m4^{-m}.
$$

Take the last $N=3^r$ letters in chronological order and repeat this block. Its logarithmic return count at modulus $3^{r+1}$ is

$$
d_r=\max(0,r-v_3(A_r)),\qquad A_r=\sum_{j=0}^{N-1}b_{N-j}4^j.
$$

An exact real address determines the past. How much can one infer from a long prefix?

## The latest third leaves every answer possible

Put $h=N/3$. Keep the most recent $h$ digits. Each older run of $h$ weights covers all residues equal to one modulo three, exactly once modulo $3^r$. This follows from the order of four. To correct a sum to any target choose one, two or three weights according to the required difference modulo three. Pick all but the last in the first run and use the second run to supply the exact remainder. This works from $r=2$ onwards.

Thus slopes within one interval of width $4^{-h}$ can have one hidden phase or $3^r$ phases, and every intervening power of three. Extending farther into the past leaves all completed windows untouched.

## Every profile occupies full dimension

Fix any sequence $0\le e_r\le r$. Require $d_r=e_r$ simultaneously. For large $r$ reserve disjoint pairs of weights differing by $3,6,12,24,\ldots$ modulo $3^r$ and two extra weights. Choosing one from each pair permits a binary correction after the extra weights handle the residue modulo three. All remaining bits are free. The draft proves there is room to choose the pairs without collision.

Through digit $n$ only $O((\log n)^2)$ positions need be reserved. Fair choices at the other positions give a cylinder mass bound proving dimension $1/2$, the same as the entire attractor. This holds for permanent splitting at the sampled lengths, maximal defect, and alternating extremes. Dimension alone says nothing about their relative probabilities.

## What happens almost surely?

[Draft 2, Section 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvi-coupling.pdf#page=9) gives an exact conditional law. Choose independent fair digits. Given the most recent $h=3^{r-1}$ letters, the residue of $A_r$ is uniform with probability $1-4^{-h}$. With the remaining probability it equals the known contribution plus $h$ modulo $3^r$. The proof multiplies the Fourier factors for two complete runs of older weights.

The exceptional probabilities sum to a finite number. Almost surely $d_r/r$ tends to one, and the limiting frequency of losing exactly $j$ units from maximum is $2/3^{j+1}$. Thus exact maximum occurs two thirds of the time. Every single prescribed infinite profile has probability zero, even though its set has dimension one half.

[[A tensor that reads its own clock]] gives a separate autonomous mechanism.
