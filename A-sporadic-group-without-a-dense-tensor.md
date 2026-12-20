# A sporadic group without a dense tensor

*[[Finite groups as tensors]] · Research note 7 · 19 December 2026*

A multiplication tensor of order three for $M_{11}$ would have $7920^3$ slots and $62\,726\,400$ ones. To get the arithmetic histogram we need neither array. Use the [ATLAS standard generators](https://brauer.maths.qmul.ac.uk/Atlas/spor/M11/) acting on eleven letters.

Start at the identity permutation, append each generator and queue newly encountered permutations. When the queue empties the set is closed under the generators and contains every positive word. Finiteness supplies inverses. Compute each order by taking the least common multiple of cycle lengths. The [reproducible calculation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/group-tensors/survey.py) gives the following counts.

| Order | 1 | 2 | 3 | 4 | 5 | 6 | 8 | 11 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Elements | 1 | 165 | 440 | 990 | 1584 | 1320 | 1980 | 1440 |

At two there are 165 readings of one, 990 of one half, 1980 of one quarter and 4784 zeros. The identity contributes infinity. All 1320 elements of order six disappear into the zero class at every prime. [[The growth spectrum of a group]] explains why.

## What scales

The method stores each permutation once, so storage still grows with the order. A further reduction is to take one representative of each conjugacy class, weight its order by the class size and aggregate. This works because a class has constant element order. For two-element probes, independent conjugation of the two elements can change the answer. Use simultaneous conjugation instead. After fixing the first representative, the remaining symmetry is its centralizer.

**Experiment to run next.** Compare the cost of this centralizer procedure with reading all commuting pairs. The total number of commuting pairs is already $|G|$ times the number of conjugacy classes, since each class contributes its size times its centralizer order. The more informative target is the distribution of nonidentity commutator orders. This is where exceptional symmetry might buy a measurement advantage.
