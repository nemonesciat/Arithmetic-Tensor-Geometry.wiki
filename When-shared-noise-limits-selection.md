In [[Quadratic noise and the price of a reading]], replace independent unit-variance errors by unit-variance errors with common correlation $0\le\rho\le1$. A cleared sum on $s$ sites has variance $d^2s(1-\rho+\rho s)$. The shared fluctuation contributes quadratically in the support size.

Theorem 11 of [[Paper XXIII Can internal observers tell two worlds apart]] uses simultaneous bounds for $d^2s$ and $d^2s^2$ to obtain

$$
\min V=100^r\min_{0\le j\le\lfloor r/2\rfloor}(49/50)^j(1-\rho+\rho\,2^j).
$$

Adding a pair to $j$ existing pairs helps precisely when $\rho<1/(1+48\cdot2^j)$. The first tie is at $1/49$. Fixed positive correlation bounds the useful number of pairs. If $\rho=2^{-\beta r}$ for $\beta\ge0$, the limiting variance per copy measured by the $r$th root is $100(49/50)^{\min(\beta,1/2)}$.

This is an unnormalized noise calculation. It does not compare prediction accuracy for a common target. [Bach on SGD](https://francisbach.com/asymptotic-analyses-of-sgd/) motivates the covariance question. The mask optimization uses [[Why pairs suffice at every depth]].
