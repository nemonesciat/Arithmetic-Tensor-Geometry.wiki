# How small can a group realization be

*[[Finite groups as tensors]] · Draft for review*

There are different size questions for a universal law, a specified map and a specified growth limit.

## Universal, fixed encoding

For every integral $d$-linear law on a rank-$r$ module, use the same encoded input basis and vary only a linear readout left inverse to the encoding. Then the ambient rank is at least $r+r^d$. Indeed a linear relation among the inputs and ordered product vectors first loses its input coefficients by applying the zero-law readout. Selecting a law supported on a single tuple proves its coefficient in the relation also vanishes. The cyclic shift construction in [[Are tensors or algebras more fundamental]] gives a group of order $dr^d$. For binary products a nonunital associative algebra attains the lower bound.

## Exact abelian three-tag minimum

For the map $2Q$ of [[Projected group multiplication and transcendence]] the smallest abelian group with three distinct fixed basis tags and a linear projection realizing the map directly is $C_{11}$ in the sense that the minimum order is eleven.

The three double tags and three cross sums must have six distinct images by the prescribed coefficients. None can lie in the input set $S$. A unit cross coefficient could only fix the intended output tag if the other summand were zero, which is impossible because its double must change. The six ordered differences of distinct tags are distinct by uniqueness of the unordered sums. They avoid zero and $S\cup(-S)$. Thus order at most ten would force $S=-S$. If there is an inverse pair, the third tag is self-inverse and its double collides with the pair sum. Otherwise all three doubles coincide. Tags $1,3,8$ modulo eleven attain the bound.

## Pure mask search

For the exact four self terms and one mixed term per orientation used in [[Paper VIII Realizing operations and growth by deletion]], 4447 is the first prime modulus in the three-coset search. Run [deletion.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/deletion.py) with the search flag described in the repository. This search fixes the three classes to be the cosets of an index-three subgroup of a multiplicative subgroup. Other patterns, composite groups and other recurrences could be smaller. The minimum order for transcendental growth itself remains unknown.
