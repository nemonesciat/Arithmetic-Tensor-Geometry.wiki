[[Applied arithmetic tensor geometry]] · [[Birch and Swinnerton Dyer and arithmetic tensor geometry]]

## How can an average hide a missing direction?

**External theorem.** The [rank manuscript over the rationals](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/build/main.tex#L265-L295) proves two implications. Independent points force initial Taylor coefficients at one to vanish. Vanishing forces independent points. Together these give rank equality. [Formal check report](https://math.mit.edu/~drew/openai-bsd/).

**Exercise.** Choose $(1,1)$ or $(1,-1)$ with equal probability and take the outer product. The mean matrix is the identity. Every sample has rank one.

**A stronger test.** Suppose a positive semidefinite random matrix has rank at most $k$. Include zeros among its largest $k$ eigenvalues. If their expected sum of squared deviations from $a>0$ is less than $a^2$, some realization has rank $k$. Otherwise a missing eigenvalue alone costs $a^2$ every time.

In the [manuscript sketch](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/build/main.tex#L993-L1042), $k=4r$ for positive requested rank $r$, and $a=1/4$. The missing direction costs $1/16$, while the expected loss tends to zero. Obtaining the estimate and getting from real directions to rational points are separate tasks. The [dependency paragraph](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/build/main.tex#L1166-L1176) places ATG in the restriction families of companion papers.

## Where the register example belongs

The [positive-characteristic Tate paper](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L237-L283) gives the full BSD formula in the global function field setting. Its [rank amplification example](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L498-L535) suppresses wrong shifts under tensor powers. Five independent tensor factors reduce four wrong fractions of one half to a total of one eighth. This is a different argument from the Gram calculation. The rational rank result alone does not establish the leading coefficient formula over the rationals.

[Worked examples and sources](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/number-theory.md#3-birch-and-swinnerton-dyer--recovering-independent-directions) · [[How the rest of the December 19 release uses arithmetic tensor geometry]]
