# Tensor Space workshop on finite groups

*[[Finite groups as tensors]] · Research note 8 · 19 December 2026*

Hide the group names. Each cell is the unique output of the multiplication tensor at the indicated row and column. Zero labels the identity in both tables.

![Two multiplication tables. The cyclic diagonal reads 0,2,0,2 and the Klein diagonal reads 0,0,0,0.](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/group-tensors/table.svg)

[Printable plate](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/table.pdf) · [Tensor Space source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/table.mjs)

## Run the experiment

1. Cover the off-diagonal cells. Reveal the square of one nonidentity label. A nonzero output settles the choice. A zero leaves both groups possible. A second distinct nonidentity square settles it. Explain why relabeling cannot spoil this strategy.
2. In characteristic two replace the four basis vectors by $1,X,X^2,X^3$ in the cyclic case, with $X=g-1$ for a generator. For the Klein group take $1,X,Y,XY$ with $X=g-1$ and $Y=h-1$ for independent generators. Multiply. One ring has a nonzero cube of an augmentation element. In the other every augmentation element squares to zero.
3. Over the complex numbers label each Fourier coordinate by a character. A product is now coordinatewise in both cases. Ask which vector represents a single group element. To answer, transport the copying operation as well. See [[From a tensor to a representation]].
4. Predict the two modular asymptotic subranks. A count of zero squares alone distinguishes this pair. For arbitrary abelian groups use the entire filtration in [[Group tensors in the asymptotic spectrum]].

## Proposed interactive version

The plate is static. A future view could maintain a set of possible labeled tables, starting with every relabeling fixing zero. On each reveal retain exactly the tables with the observed cell value. Display separate counts of labeled tables and remaining isomorphism types. Distinguish revealed cells from consequences forced by all survivors. A switch should change the permitted operation between a cell, a power test and a commutator. Export the chosen labels and answers so a reader can replay the elimination.

For the next workshop, draw the nine queried labels from [[Learning a group from probes]] on a circle. Join each to the next two. Remove any two central labels and try to disconnect the remaining graph. Repeat with the 14-edge modified cube. The inability to disconnect it is the key proof step.
