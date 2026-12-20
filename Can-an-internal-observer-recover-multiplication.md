Assume the observer can connect multipliers in series and take linear combinations of their outputs, but learns only the minimum consistency cost. For a proposed $ab=c$ build $R=L_aL_b-L_c$. Zero cost means a scalar operation, so $ab-c$ may still be a multiple of the unit. Take any known nonscalar $d$. If $RL_d$ also has zero cost then that multiple must be zero.

**One step shorter.** In dimension at least three choose a complement $U$ of the unit line. For $u,v$ in $U$ write $uv=B(u,v)+s(u,v)1$. Testing $L_uL_v-L_w$ for $w$ in $U$ recovers $B$. Projecting associativity onto $U$ gives

$$
s(u,v)w-s(v,w)u=B(u,B(v,w))-B(B(u,v),w).
$$

For nonzero $u$ choose $w$ independent of $u$ and take the coefficient of $w$. This recovers the lost scalar. In dimension two, $x^2=2$ and $x^2=3$ over the five-element field yield different marked tables with identical costs through length two. These fields are isomorphic.

**Follow-up.** [[Paper XXVI Can a system discover its own consistency cost]] removes the cost oracle. Compare [[What can a world discover about itself]].

This is a statement about an observer with exact cost access, a known unit and calibrated linear operations. It gives no procedure for estimating costs from a passive trajectory. Compare [weighted automata realization](https://arxiv.org/abs/2009.01217) and [zero action determined modules](https://arxiv.org/abs/1707.09290). See [[Paper XXV Can consistency costs recover multiplication]].
