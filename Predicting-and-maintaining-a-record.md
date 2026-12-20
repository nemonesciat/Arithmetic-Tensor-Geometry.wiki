A clock has $3n$ states $3t+i$ and ticks by one modulo $3n$. One reader sees whether $i=2$. The other sees the state except for confusing states 2 and 5.

Give both readers the bit which is one at phase 1 and at state 2. The first now knows the phase. The second knows the entire state. Both can predict all their own future readings. Yet at states 1 and 4 the first reader has identical inputs and must write different next bits.

**Can any other bit work?** Let $r_i=(h_i,m)$ be a reader's observation and the common label. Require $U_i r_i=r_i T$. Each reader must update its own pair without help. Equality of the first reader's pairs persists under every cyclic translation. Within each phase its classes are cosets of one subgroup of the $n$ positions. The second reader forces positions 0 and 1 apart, so the subgroup is proper. Phases 0 and 1 also require disjoint labels.

The least possible alphabet has $2d$ symbols, where $d$ is the smallest prime divisor of $n$. Store the phase-one bit and $t$ modulo $d$. For prime $n$ the price grows without bound. With the original prediction bit the coarse reader can miss just one update per cycle by ignoring the special entry to state 2. This gives exact minimum worst-reader error $1/(3n)$ under uniform sampling with a correct starting record on each trial.

See [[Paper XXIV The cost of making a diagram commute]] and [[When clocks share a register]].
