*[[Paper VI Sharp dyadic probes for binary biquadratic forms]] · [Draft 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · [[Tensor Space workshop on adaptive observation]]*

## What is the price of choosing the next question?

For an unknown integer form of bidegree $(2,2)$ on two binary vectors, a question chooses both inputs and returns the valuation at two, capped at $H$. The goal is to predict the entire profile. Computation between queries is free. The proposed sharp deterministic worst-case depth is nine at cap one and

$$
D(H)=9+8(H-2)=8H-7\qquad(H\ge2).
$$

| Cap | Adaptive minimum | Fixed minimum or proved range |
|---|---:|---:|
| 2 | 9 | 9 |
| 3 | 17 | 36 |
| 4 | 25 | 108 |
| 5 | 33 | 144–432 |
| 6 | 41 | 288–1,728 |

At cap three, **22 bits** store the profile. **17 questions** acquire it adaptively. **36 questions** are necessary when the list is fixed. These measure different resources.

## Why the upper bound works

Start with [[Nine probes for a biquadratic form]]. The nine actual values are independent integral coordinates. A cost $j<H$ requires the answer to equal $2^j$ modulo $2^{j+1}$. A cost of $H$ requires zero modulo $2^H$. Each question therefore cuts the candidate arrays by a single linear congruence.

Candidates form a translate of a subgroup. A query maps it uniformly onto a translate of an ideal. If that translate misses zero, the valuation is constant. Otherwise, when the image has more than one element, exactly half the answers have the lowest available valuation. Each informative question at least halves the remaining set.

Remove any common content. Normalize one odd sample to one by odd scaling. An even sample has at most $H-2$ unknown bits. For each remaining odd sample the top bit is invisible. A primitive evaluation either selects that odd sample modulo two and stays odd, or multiplies its top bit by an even coefficient. Thus each of the eight remaining coordinates contributes at most $H-2$ effective bits. Lower effective precision only reduces the bound.

## Why the observer cannot do better

Answer odd at the first two distinct parity cells. Mark three odd cells in the following pattern up to row and column permutations and transposition. A dot denotes even parity.

~~~text
A B .
. . C
. . .
~~~

Any pair of cells admits at least two completions. Keep two such families, fixing the first visited sample to one. Each has $2^{8(H-1)}$ arrays. While both have varying answers, their translation subgroups agree, so the same minimum answer halves both and preserves a common subgroup. The first time a question is constant on either family, keep that family and answer for free. Such a question is unavoidable because the families have different parity profiles. This forces three questions without reducing the chosen family's size.

**Why exactly four arrays survive per profile.** Each even cell has an odd partial derivative. Its two roots modulo four lift to every precision. Evaluate at one lifted root per even cell and at the second branch in positions $(0,2)$ and $(1,0)$, indexing from zero. Delete the fixed pivot column and divide the two other odd columns by two. After subtracting partner rows, the even block reduces to the identity and the remaining two rows on A, B, C before pivot deletion are $(1,1,0)$ and $(1,0,1)$. Deleting any pivot leaves an invertible pair. Thus only two invisible top bits remain. The paper gives the derivative calculation.

The adversary keeps at least half on each other call. The depth is at least $3+8(H-1)-2=8H-7$.

## The gap grows exponentially

For $H\ge3$ replace the isolating perturbation from the fixed proof by $2^{H-2}x^2yz$. Inside the same projective cell the separating condition picks out a unique slope $t/x$ modulo $2^{H-1}$ for each $z/y$. Shifting the slope by multiples of four makes $2^{H-3}$ disjoint tests necessary in each of 36 cells. This proves a fixed lower bound of $36\cdot2^{H-3}$. [[Why 108 fixed questions suffice]] sharpens the result at cap four. [[The geometry of learning tensor properties]] gives efficient selection on the hard patterns. The unrestricted singular case remains open.

[Simulator](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/adaptive.py) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Adaptive.lean) · [Review scope](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/memory-review.md). The full decision-tree and determinant proofs are written arguments for review.
