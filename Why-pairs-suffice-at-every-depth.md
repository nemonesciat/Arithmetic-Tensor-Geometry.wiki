In the 100-site example from [[When two copies beat separate measurements]], let $d$ clear a nonempty mask in the tensor lattice and $s$ count its entries equal to one. Theorem 10 of [[Paper XXIII Can internal observers tell two worlds apart]] gives the exact minimum for every $\lambda\ge0$.

$$
\min d^\lambda s=\min_{0\le j\le\lfloor r/2\rfloor}(2\cdot70^\lambda)^j\min(100,10^\lambda)^{r-2j}.
$$

A coordinate containing background sites lets us slice off a single copy at no disadvantage. On the remaining binary cube put $t,u,v$ equal to the valuations of $d$ at 2, 5 and 7. Face differences force binary polynomial degree at most $t$. The [Reed–Muller distance bound](https://arxiv.org/abs/2002.03317) forces at least $2^{\max(0,r-t)}$ selected words. Background differences and the low-degree monomials imply that each pair of valuations sums to at least $r$. Combining these bounds gives a product of pairs and singletons with no larger denominator or support on the binary cube.

The exact squared cost relative to separate observations is $(49/50)^{\lfloor r/2\rfloor}$. The asymptotic threshold is $\log(5000)/\log(70)$. This determines [[An asymptotic price curve for observation]] for this example. Finite hard budgets are a separate optimization problem. See [[When shared noise limits selection]].
