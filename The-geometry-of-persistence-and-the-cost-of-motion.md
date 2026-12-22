# Paper XXXIX · Traveling transitions and metric recovery in a nonlinear field model

[Current manuscript](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xxxix.pdf) · [[Volume III research programme]]

Paper XXXIX · [Review draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxix-inertia.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxix-inertia.tex) · [[Inertia and the cost of preserving a record]] · [[Research synthesis]]

**Draft 2** · [[Scale selection and joint reconstruction]] · [Discussion of information and inertia](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/The-inertia-of-information)

## Can a field with massless waves carry a massive object?

Yes in a classical nonlinear model. Imagine a line of unit arrows. Point them north at one infinity and south at the other. Neighboring arrows resist abrupt changes. A second energy cost favors the poles, but near either pole it grows only as the fourth power of a small tilt. Tiny waves therefore propagate without a linear mass term. Spreading the entire transition leaves too many arrows tilted. Squeezing it makes neighbors differ too sharply.

[Theorem 1](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-1/) balances the two costs exactly. In units with wave speed one the energy concentrated around the transition is πμ/2 at rest. Its momentum changes at the same rate with small velocity. There is no wall holding the center in place. We supplied the nonlinear strength μ and the choice of opposite vacua. Free photons and formation from arbitrary waves remain outside this example.

The [scalar sine-fourth kink](https://doi.org/10.1143/PTP.128.615), [orientational degrees of freedom on walls](https://arxiv.org/abs/1407.7144) and [Skyrmions with massless pion fields](https://arxiv.org/abs/hep-th/0602220) are precedents. The existence of massive solitons in gapless theories is established.

## Three different budgets

1. **Keeping the transition compact.** [Theorem 2](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-2/) measures width by the kinetic response when all arrows rotate around the polar axis. Compressing that response to a small value w costs approximately 2/w. This measure is distinct from a bound on the diameter.
2. **Moving and remembering.** [Theorem 3](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-3/) identifies the speed at which Lorentz contraction alone meets a response cap. Separately, ever weaker, wider tails can carry a fixed angular charge at arbitrarily little extra energy. A protected core need not keep the charge localized. This is a statement about possible configurations, not an observed decay.
3. **Preserving a finite pulse.** [Theorem 6](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-6/) returns to the three-channel model of Paper XXXVIII. At a specified matching of binding and kinetic coefficients, limiting the root mean square radius keeps an energy barrier positive past the unrestricted momentum threshold. The proof charges the auxiliary channel for the gradient needed to fit it inside the radius budget. For large allowed radius R the guaranteed window scales as 1/R⁴ and the barrier lower bound as 1/R⁶. The sharp exponents are unknown.

## What an observer can recover

[Theorem 4](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-4/) lets the angular distance between directions depend on latitude. Translation along a meridian misses the change entirely. To reveal it, alter the potential by known weights and measure the response to a small rotation. Comparing complementary weights isolates one cosine coefficient at a time. Recovering all of them determines the angular metric in a calibrated coordinate system. The measurements recover an internal geometry. They cannot tell us how many spatial dimensions our universe has.

[Theorem 5](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxix-5/) puts an arithmetic price on the controls. In the example below two distinct metrics give the same response to unweighted rotation. The smooth control is fixed at one half. The matched control can reproduce the pattern being sought.

| Harmonic order | Difference with smooth control | Difference with matched control |
|---:|---:|---:|
| 2 | 3/32 | 1/8 |
| 8 | 3/2048 | 1/8 |
| 16 | 3/524288 | 1/8 |
| 32 | 3/34359738368 | 1/8 |

The second instrument buys lower precision requirements with finer control of the interaction. Compare [Gerth and colleagues on moment inversion](https://arxiv.org/abs/2104.06029).

## Does the kink have an arithmetic ladder of internal frequencies?

**No positive square-integrable linear vibration exists in either polarization of the round example.** This is a supplementary calculation in the same spirit as [Khare and Saxena on power-law tails](https://arxiv.org/abs/1810.12907).

Set the center to zero and use the dimensionless coordinate y = μx. The two tangent zero modes are translation and orientation. Their amplitudes in an orthonormal frame, up to constants, are f₁ = 1/(1+y²) and f₂ = 1/√(1+y²). For orientation the orthonormal amplitude is sin(θ) times the change in azimuth.

The quadratic energy separates because the background azimuth is constant. In the longitudinal direction expand the completed square of Theorem 1. In the transverse direction the spatial term is the integral of sin²(θ) times the squared azimuth derivative. Each gives a scalar operator D*D, with D = d/dy − f′/f for its own zero mode. Hence the potential is f″/f. Explicitly the two potentials are

$$
V_1(y)=\frac{6y^2-2}{(1+y^2)^2},\qquad
V_2(y)=\frac{2y^2-1}{(1+y^2)^2}.
$$

Both are bounded and integrable. Factorization excludes negative eigenvalues and fixes the one-dimensional kernel in each channel. To see why positive eigenvalues fail, suppose −u″ + Vu = k²u for k > 0 and u square integrable. Bounded V gives a square-integrable second derivative and therefore a square-integrable first derivative. The vector (u, u′/k) tends to zero at infinity. Rotate away the free oscillation. The remaining vector has derivative bounded in norm by |V|/k times its norm. A nonzero solution therefore has norm bounded below on the positive half-line by its initial norm times exp(−∫|V|/k), a contradiction.

The kink has a definite rest mass and two zero modes. There is no discrete ladder of positive trapped frequencies here. The prime ratios in Paper XXXVIII depended on closing multiple paths under simultaneous resonance constraints. This model provides a control where those constraints are absent.

## Review priorities

Check the diffuse-tail construction, the existence of a data set attaining each momentum in Theorem 3 and the variance estimate at the critical matching in Theorem 6. We have not established priority for these refinements. The next experiment should compare the recovery methods under simultaneous calibration and measurement error.

[Python checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/07-inertia) · [Lean rational certificates](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Inertia.lean) · [TensorScript ordered identities](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm). The continuum proofs are written arguments.
