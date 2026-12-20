The most useful classification begins by naming what the observer wants to know. Given laws $\ell$ and a record $R(\ell)$, a question $P$ can be answered exactly when it factors through that record.

$$
R(a)=R(b)\quad\Longrightarrow\quad P(a)=P(b).
$$

The converse construction assigns the common answer to each reachable record. Real-valued questions with this property form an algebra, closed under addition and multiplication. A more informative observer can reproduce the less informative one's answers.

**The ring realizes a whole hierarchy.** In [[Can a tensor record its own law]] the reader with access to a set $S$ of final registers knows precisely the functions of the bits indexed by $S$. A reader at $T$ can simulate it exactly when $S$ is contained in $T$. To disprove a comparison, flip a bit in $S$ outside $T$. This realizes the Boolean lattice of subsets. Two observers may have the same number of bits without either being stronger. Two separate readers can learn a parity by comparing records that individually give no evidence for that parity under independent fair bits.

**With noise.** Link two laws if some outcome is possible under both. A question is answerable without error precisely when it is constant on connected components of this graph. A noisy bit channel with crossover strictly between zero and one half eliminates zero-error recovery from any finite number of independent repetitions, yet the error can be made arbitrarily small. Distinguish exact knowledge from achievable accuracy.

For the noisy comparison order use stochastic postprocessing as in [Blackwell](https://doi.org/10.1214/aoms/1177729032) and [Fritz and coauthors](https://arxiv.org/abs/2010.07416). The [Lean file](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/InternalRecord.lean) proves the deterministic criterion and the subset order.

See [[Information geometry for internal observers]] and [[Paper XXII The geometry beyond an orbit]], p. 13.
