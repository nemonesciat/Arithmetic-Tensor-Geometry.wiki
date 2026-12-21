# Entire recurrent graphs and unbounded computation

[[Computational power of a fixed tensor]] · [Rank-one proof module](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/RankOneOrder.lean)

[[Paper XXXV Arithmetic realizations]] · [[Theory of arithmetic realizations]] · [Exact tests](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/04-realizations) · [TensorScript](https://github.com/nemonesciat/TensorScript/wiki/Arithmetic-Realizations)

## Why “entire” matters

Embedding a three-cycle leaves open whether an unrelated fixed point can capture other inputs. The guarded construction has exactly three periodic points for this example. Every grid trajectory joins that cycle. For a general finite rule every prescribed edge is reproduced on encoded states, and every grid path enters that code. The full grid also has transient states outside the code.

Each valid input has one lit label and a clear flag. Zero labels select a default. Two or more labels raise the flag. A raised flag forces the default and clears itself. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Entire.lean) verifies this controller. The written bound first brings even large lattice inputs into duplicated binary coordinates.

## What the error carries

A write of (3z,4z) is invisible to the readout 4x − 3y. If its rounding error is (e,h), reading the rounded result returns 4e − 3h. The sign survives because rounding precedes cancellation. After cancellation there is no way to reconstruct it. Rotating both the grid and data preserves this relationship. Rotating the data relative to the grid can break it. This classical threshold operation has no quantum speedup implication.

## Where the memory comes from

A finite-dimensional contraction on a fixed grid eventually repeats. Put the same small circuit at every site of an unbounded tape instead. A bank of detectors recognizes the eight possible three-bit neighborhoods. An OR selects those with output one. Two synchronous updates simulate one elementary cellular step, including [Cook's Rule 110 construction](https://arxiv.org/abs/0906.3248). A finite ring supports a bounded experiment. Universality uses the infinite tape and legal inputs.

## What to measure

- Capacity depends on rank and the number of grid thresholds cut by the affine image. Under the draft's hypotheses, rank one in p coordinates allows at most p+1 recurrent points.
- Replication and averaging correct sufficiently sparse binary flips in each coordinate block. Fixed physical separation costs a number of replicas proportional to inverse grid spacing squared.
- A scalar fixed-point signal reveals binary differences, but even all limiting block frequencies can agree between an algebraic irrational and a transcendental center. Changing digits at square positions proves this obstruction.

Revision 3 attains the bound with a single cycle in rank one and no unwanted cycles. The analogous question for higher ranks remains open.
