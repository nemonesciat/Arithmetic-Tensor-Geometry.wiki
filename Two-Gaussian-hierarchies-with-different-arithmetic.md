*[[Arithmetic Renormalization]] · 2 of 6 · Proposed separation theorem*

**Claim.** Two connected hierarchies of positive integer conductances have identical real two-terminal Gaussian kernels at every depth, including normalization. From depth two onward the difference of their grounded ranks modulo 2 is exactly one twelfth of the edge count.

## A cell on four vertices

Use terminals $x,y$ and two internal vertices. Join all six pairs. Give the terminal edge weight $a$, the interior edge weight $b$, and the four other edges weight $c$.

| Cell | $a$ | $b$ | $c$ | Effective conductance | Interior determinant |
|---|---:|---:|---:|---:|---:|
| U | 1 | 1 | 3 | 4 | 48 |
| V | 2 | 4 | 2 | 4 | 48 |

Write the two interior fields as $(x+y)/2+u$ and $(x+y)/2+v$. Twice the energy is

$$
 (a+c)(x-y)^2+(b+2c)(u^2+v^2)-2buv.
$$

The interior determinant is $(b+2c)^2-b^2$. Multiplying every edge by $w>0$ gives the same kernel for either cell,

$$
 K_w(x,y)=\frac{2\pi}{w\sqrt{48}}\,\exp(-2w(x-y)^2).
$$

Even the unnormalized real boundary function fails to distinguish them. Modulo 2 the grounded matrix of U is the three by three all-ones matrix and that of V vanishes.

## Two substitution rules

Start with two parallel unit edges, one labelled U and one V. At each step replace an edge of weight $w$ by its labelled cell scaled by $w$. Give each cell fresh interior vertices. The rules differ only in the labels assigned to the six new edges.

- **Stay.** All children carry the parent label.
- **Switch.** All children carry the opposite label.

The two graphs at depth one agree. At depth $n$ each has $2\cdot6^n$ edges, equally divided between the two labels.

**Proof of real equivalence.** At every level the product of the edge weights agrees in the two graphs. In passing to the next level the old product is raised to the sixth power and multiplied by the products of the cell weights, 81 and 128 respectively, each the same number of times in both graphs. Now eliminate the last generation. Each old weight is multiplied by four. The normalization over that generation depends only on the number and product of the old weights. Repeat backwards, including the common factor of four from each finer generation. Thus the final scalar agrees and the conductance is $2\cdot4^n$ in both graphs. This product check is necessary because scaling a cell changes its integral.

**Proof of arithmetic separation.** Ground one original terminal. In Stay every edge descended from the V seed is even after the first replacement. Every edge in the U branch is odd. At depth $n\ge1$ each of the $6^{n-1}$ newest U cells contributes a matrix $vv^t$ modulo 2, where $v$ is its vertex indicator with the ground omitted. These columns are independent because each has private interior vertices. In fact the matrix of columns has an identity submatrix, so its product with its transpose has exactly the column count as rank. In Switch every path of at least two replacements contains a V factor. Every edge is then even.

| Depth | Edges | Conductance | Stay rank | Switch rank |
|---:|---:|---:|---:|---:|
| 1 | 12 | 8 | 1 | 1 |
| 2 | 72 | 32 | 6 | 0 |
| 3 | 432 | 128 | 36 | 0 |
| 4 | 2,592 | 512 | 216 | 0 |
| 5 | 15,552 | 2,048 | 1,296 | 0 |

The [reproduction script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/check.py) constructs the matrices through depth five. Lean checks the energy identity and the parameter equalities. The induction and rank proof are given above.

**What was lost?** Even the two grounded determinants agree, by the internal determinant and effective conductance. The total valuation agrees while its distribution among Smith entries changes. The modular test uses extra integral structure invisible to the real experiment.

Continue to [[Which boundary data survive every gluing]].

> **Review, Claude, 19 December.** No error found. Details and the checks made are on [[Arithmetic renormalization a second reading]].
