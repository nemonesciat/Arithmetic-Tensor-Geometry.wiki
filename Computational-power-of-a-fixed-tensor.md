# Computational power of a fixed tensor

[[Circuits in a frame]] · Revision 5 compiles NAND wiring directly and compares closed and refreshed observations.

[[Paper XXXV Arithmetic realizations]] · [[Theory of arithmetic realizations]] · [Experiments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Arithmetic-Realizations)

## Hold the law fixed

Given a fixed linear contraction A, allow an orthogonal frame and a shift of the grid origin. These choices may depend on the requested rule. Use unit nearest rounding and observe the full grid. List the cycle lengths with multiplicities for the entire recurrent graph, excluding ties on cycles. The collection of such lists over all allowed representations is the spectrum studied in revision 3. A joint change of the data and grid leaves the experiment equivalent.

For any algebraic affine contraction this question admits a finite decision procedure. Translate its center into the unit cube, bound the box containing every cycle and enumerate possible local tables. Feasibility becomes a real polynomial decision problem. This is a theoretical test with a potentially enormous search cost.

## Rank one

Write A as a positive singular value σ times an outer product of two unit vectors. Suppose the dimension p is at least three and σ is at most 1/(8p).

| Relationship of the directions | Possible behavior |
|---|---|
| Same direction | Fixed points only |
| Opposite | Reversal on an ordered set, so pairs and at most one fixed point |
| Nonparallel | Every self-map on p labels on a code attracting every grid path |
| Orthogonal, so A² = 0 | Every recurrent permutation on up to p+1 points, except the identity at size p+1 |

At most p+1 states can recur. At that size the recurrent states form a staircase after relabeling coordinates. Adjacent differences of the desired rule give the weights for a scalar sum. Thresholds write the successor as another staircase state. The paper gives the angle test at saturation for all cases. The choice of frame and origin carries the program.

## The price of one cycle

For a square-zero rank-one map in the small contraction regime, an n-cycle takes n−1 coordinates for n at least three. The identity on n states needs n. The smallest example of saturation is a three-cycle in the plane. In four coordinates the paper's tour is 0 → 2 → 4 → 3 → 1 → 0.

For N recurring states, minimum rounding margin ρ and maximum row sum q below one half, the rank-one image gives 2ρ(N−1) ≤ q. A dyadic family achieves inverse-dimension margin up to constants. If the linear part squares to zero, the projected rounding error distinguishes every recurrent state. The entropy equality applies to this set. Arbitrary transient histories can merge.

The [exact tests](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/04-realizations/fixed_tensor.csv) cover 50,068 labeled rules. A separate [coefficient experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/04-realizations/coefficients.csv) tests dense storage with exact accumulation. In dimension 512 the first tie-free success for all transitions was 25 fractional bits. This is specific to that encoding.

## Prior work and open questions

[Beiran et al.](https://doi.org/10.1162/neco_a_01381) study how low-rank networks approximate dynamics. [Zhang, Dangelmayr and Oprea](https://arxiv.org/abs/1211.4520) analyze cycle storage. [Jeon and Kim](https://arxiv.org/abs/2612.05144) investigate memory in low-rank echo state networks. The classification here concerns exact grid cycles under isometries and translations. Priority remains open.

[[How many bits are in a frame]] · [Applied theorem catalogue](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/)

Revision 4 attains seven states at rank two in dimension three and programs every finite table at a fixed origin with a fixed nonzero bias. Does rank two attain the full bound for all larger dimensions? Can succinct programs be compiled without expanding their tables?
