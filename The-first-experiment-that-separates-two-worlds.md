Use a single seed $e_0$ and read only the last coordinate. Distinct basis vectors multiply to zero. Both worlds satisfy $e_i^2=e_{i+1}$ up to the last index. The chain ends in $e_{n-1}^2=0$. The cycle ends in $e_{n-1}^2=e_0$.

Every basis vector can be prepared. To read a hidden coordinate $i$, multiply the unknown state successively by the prepared vectors $e_i$ through $e_{n-2}$. Thus both worlds are minimal. The common kernel of the basis multiplications is the last line in the chain and zero in the cycle. Their costs are $n-1$ and $n$.

For a difference to appear, the computation must reach the last vector, square once more, then bring the result back to the last coordinate. A binary tree with leaves at height zero needs height $2n-1$. The shortest unrolled witness uses $3\cdot2^{n-1}-1$ leaves.

| Dimension | First height | Minimum leaves |
|---|---:|---:|
| 2 | 3 | 5 |
| 3 | 5 | 11 |
| 4 | 7 | 23 |
| 10 | 19 | 1535 |

Reusing intermediate states reduces the witness to $2n-1$ multiplication gates. The general height bound is classical, due to Seidl as recorded in [Proposition 11](https://jmlr.csail.mit.edu/papers/volume16/marusic15a/marusic15a.pdf). The example attains it for the minimum-cost question alone. See [[Paper XXVI Can a system discover its own consistency cost]], Theorem 3.
