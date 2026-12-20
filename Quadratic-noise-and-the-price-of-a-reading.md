[Francis Bach’s article on stochastic gradient descent](https://francisbach.com/asymptotic-analyses-of-sgd/) distinguishes forgetting the initial condition from fluctuations that remain. In his opening example the objective is quadratic, so the gradient step is affine. In our recording ring the evolution itself is quadratic.

Take curvature $hI$, constant step $0<\gamma<2/h$, deterministic initial error and independent zero-mean gradient errors of covariance $\sigma^2 I$. With $a=1-\gamma h$, the mean error after $t$ steps is $a^t E_0$. The covariance is $v_t I$ with

$$
v_t=\gamma^2\sigma^2\frac{1-a^{2t}}{1-a^2}.
$$

For a scalar detector that adds the errors on $S$ and multiplies by the integral clearing factor $d$,

$$
\mathrm{Var}(Y)=v_t d^2 |S|.
$$

This is precisely the squared Euclidean price times a common factor. Conversely, if this formula holds for every such reading, singleton readings force equal variances and pairs force every cross-covariance to vanish. Independence is stronger than necessary.

For correlated errors, use the full covariance form $d^2 e_S^\top C_t e_S$. Two perfectly aligned errors of variance one add to variance four. Opposite errors cancel. The selection size alone no longer predicts the noise.

The 2% saving in [[When two copies beat separate measurements]] applies to the unnormalized noise power under the stated assumptions. Rescaling by the denominator removes its contribution, and different selections can have different signals. To compare learning at equal accuracy, specify a common target and include bias.

See [[Why the Euclidean exponent appears]] and [[Paper XXIII Can internal observers tell two worlds apart]], p. 16.
