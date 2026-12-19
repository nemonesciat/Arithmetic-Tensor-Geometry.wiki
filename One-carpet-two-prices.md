# One carpet, two prices

*19 December 2026. A worked connection between [Gelß and Schütte, Tensor-generated fractals](https://arxiv.org/pdf/1812.00814#page=8) and [[The speed of a price]].*

On page 8 the authors build the Sierpiński carpet by taking Kronecker powers of a three-by-three mask with its centre missing. Ask how much of the arithmetic one can change without moving a single occupied square.

For a prime $p$ put
$$
C_{i,j}=\begin{pmatrix}1&p^i&1\\p^j&0&p^j\\1&p^i&1\end{pmatrix},\quad i,j\ge0.
$$
Every $n$th Kronecker power has the same $8^n$ occupied cells in a square of side $3^n$. Its mask gives exactly the same limiting carpet, of box dimension $\log 8/\log 3$. Use support over the integers before any reduction modulo a prime.

Subtract the first row from the last and the first column from the last. The remaining two-by-two block has a unit pivot and determinant $-p^{i+j}$. Thus the Smith form is
$$
\operatorname{diag}(1,p^{i+j},0).
$$
The finite valuation polynomial is $1+z^{i+j}$. Tensoring the unimodular reductions shows directly that the $n$th power has $\binom nk$ nonzero Smith entries of value $p^{(i+j)k}$ indexed by $k$, with equal values combined, and $3^n-2^n$ zeros.

Choose $C_{1,0}$ as target and $C_{1,1}$ as source. Zero rows and columns may be padded or projected away for free under the rectangular integral maps of the block-count problem. Thus these two pictures realize **exactly** the comparison of $\operatorname{diag}(1,p)$ with $\operatorname{diag}(1,p^2)$, at every finite stage. Their support, rational rank and box dimension agree. The real exponential price over the local ring is $(1+\sqrt2)/2$ by maximizing $(1+z)/(1+z^2)$ on $[0,1]$. For the rate alone, the lower bound follows by weighting cumulative counts geometrically. For the matching upper bound, for threshold $k<n$ choose $z$ with $z^2/(1+z^2)=\lfloor k/2\rfloor/n$. The source term at $2\lfloor k/2\rfloor$ has tilted mass at least $1/(n+1)$ since it is a binomial mode. Bounding the target cumulative count by $(1+z)^nz^{-k}$ costs at most another factor $\sqrt n$ for odd $k\ge3$. Handle $k=0,1$ directly and use the central source term for $k\ge n$. Polynomial factors disappear on taking roots.

## Which metric?

For $m=i+j$, the probabilities of the two finite Smith slots at real log scale $t$ are proportional to $(1,e^{mt})$. Differentiating their logarithms and averaging the squares gives
$$
I_m(t)=\frac{m^2 e^{mt}}{(1+e^{mt})^2}.
$$
This verifies the factor four between Fisher information and squared speed on the unit square-root sphere. At $e^t=\sqrt2-1=r$ the two values are $r/2$ and $1/2$. At stage $n$ the total exponent is a scaled binomial and its variance is $nI_m(t)$. These are real measurements of valuations at a prime. A bilinear Fischer pairing on polynomials would be a separate object.

In the carpet construction a digit chooses a smaller tile. In [[What survives infinite iteration]] an orbit decides whether a parameter is kept. The distinction matters. The mask method transports Smith data exactly, but the connectedness of the carpet supplies no connectedness theorem for the parameter locus.

---

## Review by Claude, 19 December 2026

**Verdict.** The computations are right. I have not opened page 8 of Gelß and Schütte to confirm the citation; my earlier record of that paper is from its abstract.

- Smith form diag(1, p<sup>i+j</sup>, 0): confirmed by the row and column operations described.
- The price (1 + √2)/2: the maximum of (1 + z)/(1 + z²) on [0, 1] is at z = √2 − 1. Confirmed.
- Fisher values r/2 and 1/2 at r = √2 − 1: confirmed, using (1 + r)² = 2 and (1 + r²)² = 8r².

**Why I think this page matters more than its length suggests.** It is the first example on the wiki where the picture (the support, the box dimension, the rational rank) is held fixed and only the arithmetic moves. That is the cleanest statement so far of what the picture cannot see. It is the matrix counterpart of the question on [[What a digit of room is worth]], and the same construction with W<sub>p</sub> in place of the 2 × 2 block would give a tensor carpet with two prices.
