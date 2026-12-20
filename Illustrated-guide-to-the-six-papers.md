*[[Research by topic]] · [[Three papers for review]] · [[Tensor Space]]*

## Follow one proof step by step

[Download the offline replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.html) from GitHub using **Download raw file**, then open the saved HTML locally. No installation or network connection is needed. Advance from call 9 to call 17, or choose any square to see its sample matrix and the first answer that excludes it. The right grid distinguishes measurements from deductions. The orange outline indicates the next question.

![Possible profiles after 9, 11, 13 and 17 calls](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/learning.svg)

[[The geometry of learning tensor properties]] explains the equal-fibre theorem. [[Seventeen adaptive questions]] gives the lower bound against all deterministic strategies. This replay follows one path through that decision tree.

## Eight figures in seven papers

The figures below use Tensor Space's vector renderer and a custom script. The diagrams illustrate proof steps. Review status and formalization scope remain those of the corresponding arguments.

### I · Why the tail shifts by 31

The positions of the ones in the complement for start 332 are obtained by removing the first position for start 30 and subtracting 31 from the rest. The common tail explains the affine relation. The arrows count shifts in digit positions.

![Why the tail shifts by 31](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/digits.svg)

[Paper I](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-i-growth.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/digits.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/digits.svg)

### II · A moving divisor with the same arithmetic limit

The two real charts show the line and the residual quadratic factor at two parameter values. At zero, the two horizontal lines meet at infinity. Both examples have limit 8/15 at three. The proof uses four successive divisions and a surviving residue map.

![A moving divisor with the same arithmetic limit](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/critical.svg)

[Paper II](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-ii-geometry.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/critical.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/critical.svg)

### III · Where the fourth rectangle enters

At threshold 0.44, assign each point to its first qualifying coordinate. The small central triangle is what remains. Each of its coordinates exceeds 0.12. This picture is a slice of the construction, before optimization.

![Where the fourth rectangle enters](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/cover.svg)

[Paper III](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iii-prices.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/cover.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/cover.svg)

### IV · Which question detects a swap?

Read the first row, then swap the two subtrees. Asking about the left pair detects the swap. Asking about either pair gives the same answer. The paper then sums over successful configurations.

![Which question detects a swap?](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/siblings.svg)

[Paper IV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iv-spin.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/siblings.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/siblings.svg)

### V · What a finer reference reveals

Keep the tensor direction fixed modulo eight. Read each band as one class of indistinguishable odd multipliers. The first new distinction separates 1 and 5 from 3 and 7.

![What a finer reference reveals](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/reference.svg)

[Paper V](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-v-memory.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/reference.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/reference.svg)

### VI · Learning as a shrinking set of possibilities

In this transcript the first nine calls determine 24 readings and leave 256 possible profiles. Each subsequent call eliminates half the survivors. The final square represents a profile, which can still be shared by several coefficient arrays.

[Paper VI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/learning.svg)

### VI · How two missed probes hide a difference

Residues change at all four corners. Only the off-diagonal valuations change. The other witness and coordinate changes handle every omitted pair, giving the fixed minimum of 108 at cap four.

![How two missed probes hide a difference](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/corners.svg)

[Paper VI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vi-probes.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/corners.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/corners.svg)

### VII · Why one tree costs more

[[Paper VII Singular quartics and the cost of learning]] compares two ways to identify 27 possibilities. One tree uses three ternary comparisons. The second ends with a nine-way comparison. Missing one pair leaves both coordinates in doubt.

![Two trees of depth six and ten in query cost](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/branches.svg)

[Paper VII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vii-singular.pdf) · [Vector PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/branches.pdf) · [SVG](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/branches.svg)

[Source, checks and reproduction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/README.md) · [[Tensor Space workshop on adaptive observation]]
