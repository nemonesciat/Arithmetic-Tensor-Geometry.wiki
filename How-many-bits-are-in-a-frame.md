# How many bits are in a frame?

[[Circuits in a frame]] · Revision 5 compiles NAND wiring directly and compares closed and refreshed observations.

[[Paper XXXV Arithmetic realizations]] · [Statements and proof links](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/) · [[Computational power of a fixed tensor]]

A machine forgets its input in two exact steps. Can the orientation of its measuring grid supply a program? In the model of Paper XXXV, yes. This result is a review draft.

## The four-letter experiment

Give four letters the prefixes 000, 100, 110, 111. Add an always-on reference bit. To implement the table (2,0,3,1), put 2 on the reference and the successive differences (−2,3,−2) on the prefix. The four dot products are exactly 2, 0, 3, 1. Thresholds at half-integers write the new prefix. The program is in the direction from which we read.

The difficulty is keeping the underlying operator fixed. A balance coordinate cancels the pairing with the write vector. A pivot cancels the pairing with the exact bias while rounding to zero. Four unused entries equalize lengths by the four-square theorem. A rational orthogonal transformation now relates every program to a single operator. See [Theorem 13](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-13/). The lattice origin never moves. Rotating the entire apparatus together would preserve the original behavior.

The bias matters. With zero bias and Euclidean norm strictly below one half, rounding can at most double the exact length. Every grid orbit reaches zero in every orthogonal frame.

## What is paid for?

With a shared code, clock, compiler and decoder, each program describes only one labelled transition table. There are 256 four-letter tables, so eight bits are necessary and sufficient. For n letters the exact worst-case fixed length is the ceiling of n log₂ n. This is an advice budget. A simple rule may have a short description. Storing all table entries or compiling an orientation may still take substantial work.

Allow one bad input out of four and a single table covers 13 tables including itself. The lower bound drops to five bits. This need not be attainable. [Theorem 14](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-14/) gives general covering bounds. Repeated errors can accumulate.

## Three different universal machines

* One fixed finite rounded contraction eventually runs on a finite recurrent graph.
* One fixed map **per size** realizes every finite table of that size by changing the frame. Dimension grows as n + 6. Even the unprogrammed frame collapses in two rounded steps.
* One fixed **local** rule can simulate universal dynamics with an unbounded tape. [Theorem 7](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-7/) uses that extra spatial resource.

## Rank and verification

[Theorem 15](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxv-15/) reaches seven states on one cycle in dimension three. With the first bit least significant the orbit is 0 → 1 → 4 → 2 → 7 → 3 → 5 → 0. Rank one permits only four recurrent states here. The general rank-two saturation problem remains open in higher dimensions.

[Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/FrameBudget.lean) checks the exact counting bound and seven transitions. [Python](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/04-realizations/frame_budget.py) checks all 50,068 rules of sizes two through six. [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm) checks reference and pivot algebra. Global capture, rational rotations and approximate covering have written proofs.

## Where this sits

[Siegelmann and Sontag](https://sontaglab.org/FTPDIR/siegelmann_sontag_tcs1994.pdf) connect analog weights and nonuniform computation. [Li, Fong and Tiňo](https://arxiv.org/abs/2308.10793) study approximation by simple cycle reservoirs. [Potukuchi and Zhang](https://arxiv.org/abs/1902.07408) study binary covering codes. The counting argument is classical. The candidate contribution is realizing the advice entirely in a rational orientation under the simultaneous constraints above. Priority remains open.
