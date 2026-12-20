Take a state consisting of two bits. One apparatus reports the first and keeps the second in memory. Another reports the first and resets the second. Their immediate readings have identical statistics for every input. Only the first leaves the observer able to determine the original parity.

## The cost of keeping future questions open

Allow an encoder to see a finite classical state $s$ and retain a label $m(s)$ without seeing the realized noise in a public outcome $Y$. Connect two states whenever they can give the same public outcome. To preserve a specific question, discard edges joining states with equal answers.

A pair of adjacent vertices cannot share a memory label. Conversely a proper coloring gives a decoder because every compatible state of the observed color gives the same answer. Thus the minimum number of memory symbols is the chromatic number. For the whole state this is [Witsenhausen's one-shot side-information result](https://doi.org/10.1109/TIT.1976.1055607). The encoder here has state access, which may be unavailable to the observer.

## A cost that jumps at zero noise

Suppose $k$ of the $n$ bits in [[Can a tensor record its own law]] are public. With perfect observations, saving the remaining $n-k$ bits suffices and is optimal. With independent positive crossover probability below one half, every public string is possible for every state. Exact recovery now requires all $n$ private bits even after finitely many repetitions.

For uniform bits the conditional entropy of the original state after one public reading is $n-k+k h_2(\eta)$. It varies continuously as the error rate $\eta$ approaches zero. A guarantee for every outcome and an average uncertainty can have very different prices.

See [[Paper XXII The geometry beyond an orbit]], p. 17 and [[Physical measurement and internal access]].
