Here the instrument is calibrated. Choose a vector $x$ and a linear reader $\ell$ satisfying $\ell(x)=0$. Record $\ell(Ax)$. Any scalar shift of $A$ is invisible.

Read all $n(n-1)$ off-diagonal entries. For each $i>1$ use $e_i+e_1$ with reader $e_i^*-e_1^*$. Subtracting the known off-diagonal contributions gives $A_{ii}-A_{11}$. These $n^2-1$ readings determine $A$ modulo scalars and hence [[The intrinsic cost of consistency]].

For $s$ independently unknown actions the worst case requires exactly $s(n^2-1)$ scalar readings. On the transcript of zero answers each question cuts the possible dimension by at most one. Until only scalar lists remain, both zero and positive cost are possible. This argument includes deterministic adaptive learners.

Compare [vector-matrix-vector queries](https://arxiv.org/abs/2006.14015). The restriction that the reader must initially read zero is essential to the interpretation. See [[Paper XXVI Can a system discover its own consistency cost]], p. 6 and [[Why both sides of a product matter]].
