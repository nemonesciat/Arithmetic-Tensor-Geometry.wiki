**Programme.** Fix a family of possible laws, an experiment and a target question. Record which distinctions are exact, which are statistically observable and which disappear under future evolution. A tensor describing an interaction and a tensor measuring the information in its outcomes live on different spaces.

| Mathematical object | Question it answers |
|---|---|
| Fibers of the record and their function algebra | Which questions have an exact decoder? |
| Stochastic channel $K(y\mid\ell)$ | How are outcomes distributed for each law? |
| Instrument $K(y,s'\mid s,a)$ | How does measurement change the state that the next experiment sees? |
| Fisher form $G$ on parameter directions | Which nearby changes are visible to first order? |
| Leading response $J_k$ and its squared form | What is the first detectable small signal when lower orders vanish? |
| Conditional entropy with a prior | What uncertainty remains on average? |

For finite experiments on the same laws use channels as objects and stochastic postprocessings as arrows, with matrix multiplication as composition. Independent detectors given the law combine by the tensor product of their conditional output distributions. For a disturbed system instead compose instruments by summing over intermediate states. These choices of composition encode different experimental assumptions.

## Three different losses

For the recording ring with uniform independent bits and a subset $S$ read through independent binary crossover noise of probability $\eta$,

$$
H(b\mid Y)=(n-|S|)+|S|h_2(\eta).
$$

The first term counts inaccessible sites. The second counts uncertainty from noisy readings. The output bits are uniform. A third loss occurs if distinct states actually merge before any reading, as in [[A weak probe on a homogeneous ring]].

## A geometric measure of loss

For positive outcome probabilities let $s_y=d\log p_y$ be the score. Under a parameter-independent channel from $Y$ to $Z$, the new score is the conditional mean of the old one. Consequently

$$
G_Y-G_Z=\mathbb E[\mathrm{Cov}(s_Y\mid Z)].
$$

For two outcomes of probabilities $p,q$ the lost information along a direction with derivatives $a,b$ is $(qa-pb)^2/(pq(p+q))$. The loss is zero when the two scores agree in that direction. This local test alone cannot certify full statistical sufficiency. See [Pollard](https://arxiv.org/abs/1107.3797) and [Ay and coauthors](https://arxiv.org/abs/1207.6736).

When all lower mean derivatives vanish at a point, the first nonzero mean coefficient $J_k$ transforms tensorially there. With fixed positive Gaussian covariance $\Sigma$, the pullback $J_k^*\Sigma^{-1}J_k$ measures distinguishability on symmetric powers of parameter directions. On repeated vectors it gives twice the leading relative entropy coefficient. Without the lower-order vanishing hypothesis higher derivatives need additional care.

See [[Paper XXIII Can internal observers tell two worlds apart]] for a pair of observationally equivalent orders with different prices for integral measurements.

[[Quadratic noise and the price of a reading]] identifies when denominator and rank directly measure output noise power. [[When does a transformation survive translation]] tests whether a new operation fits an existing description.

Continue to [[A hierarchy of observable questions]], [[Physical measurement and internal access]] and [[Paper XXII The geometry beyond an orbit]], pp. 13–18.
