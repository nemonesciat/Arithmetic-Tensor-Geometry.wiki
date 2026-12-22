# Hearing the wiring of a response tensor

<!-- library -->
[2 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlix/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLIX) · [[Reusing the library]]
<!-- /library -->

**Paper XLIX · Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlix-response.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlix-response.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Response.lean) · [Exact experiment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/response_check.py)

Can an observer infer hidden wiring by measuring how the whole system responds to motion?

## What a relative observer misses

Take two markers on a rigid ruler. You can check their distance from the ruler itself. Slide the entire ruler across a table and the two markers have no internal distance signal telling them how far they traveled. A comparison with the table would add a new measurement.

In a general model let $f$ list the readings, $Df$ their first derivatives and $W$ a positive definite cost on the rates of change. The induced form is

$$
K=Df^\top W Df,\qquad \ker K=\ker Df .
$$

A velocity preserving all readings costs zero in this term. The object can still have ordinary kinetic energy. This gives a test for any claim that preserving information produces inertia. Which degrees of freedom actually have to change? What supplies their energy and time scales?

## Wiring redistributes the response

Take an independent spin on each edge. Its field rotates through the difference between the angles of two controls. In units with Planck's reduced constant set to one, the isolated-spin adiabatic response from [D’Alessio and Polkovnikov, equation 39](https://arxiv.org/pdf/1309.6354#page=21) yields

$$
K=\sum_{e=ij}\kappa_e b_e b_e^\top,\qquad b_e=e_i-e_j,\qquad
\kappa_e=\frac{\tanh(\beta a_e)}{4a_e}.
$$

Here $a_e$ is half the energy gap and $\beta$ inverse temperature. This is a model of **induced angular inertia**. It excludes bare kinetic terms and dissipation. Changing a gap changes response while the instantaneous eigenstate rays stay the same. See also [Kolodrubetz, Sels, Mehta and Polkovnikov](https://arxiv.org/abs/1602.01062).

For any orthonormal basis of velocities the responses sum to twice the sum of the link coefficients. The share of a chosen subspace with orthogonal projector $P$ is $\sum_e\kappa_e\|Pb_e\|^2$. Compare four sites connected by three equal links.

| Wiring | Eigenvalues in units of one link | Sum |
|---|---|---|
| Chain | $0,2-\sqrt2,2,2+\sqrt2$ | 6 |
| Star | $0,1,1,4$ | 6 |

Thus the star puts two thirds of the total into its strongest mode. The common shift is invisible to both networks. This is a trace identity at fixed link strengths and coordinate normalization. There is no assertion of conservation in time. If links come only in identical indivisible units, exact equality across all relative modes requires an equal number of units on every pair.

## The inverse result

Give each edge a distinct known positive integer half-gap. Choose the labels in a narrow band so that sums of three labels are unique up to reordering, allowing repeats. Observe only the sums of the first, second and third powers of the eigenvalues. The first sum is already fixed by the dictionary.

1. In the variable $q=\exp(-2\beta)$ each moment is a rational function over the rationals. At any transcendental $q$ equality at a single exact reading forces identical functions. This includes every positive algebraic inverse temperature in the fixed units by Hermite–Lindemann.
2. In the second moment the coefficient at the sum of two distinct labels detects whether their edges meet. In the third the sign at the sum of three mutually incident edges distinguishes a star from a triangle.
3. Group the tags into maximal incident sets for which every triple is a star. Each such set of size at least two represents a vertex. Complete missing endpoints and use the known site count for isolated vertices.

On the complete graph with four sites, moving each tag to the opposite edge preserves every pair incidence, so the first two measurements agree at all temperatures. It exchanges stars and triangles. The third detects that change.

The paper gives a finite-precision alternative with a very high sufficient cost. A separate small design does much better. At $q=1/2$ with half-gaps 1 through 6, the dictionary falls outside the general theorem. Exact enumeration of all 720 assignments gives 30 arrangements up to vertex names. The second normalized moment distinguishes 15. The third alone distinguishes all 30. Its minimum separation exceeds $2^{-16}$, so rounding that ideal normalized reading to 16 fractional bits suffices. This assumes exact calibration and no error before rounding. It is a numerical design certificate, not a laboratory result.

## Evidence and prior art

The response formula, Laplacian trace and additive coding have established precedents. Compare [Gutkin and Smilansky on inverse spectral geometry](https://arxiv.org/abs/nlin/0105020) and [Nathanson on additive uniqueness](https://arxiv.org/abs/2104.12711). The proposed contribution is the particular labeled recovery theorem, ambiguity and precision test. Independent review is pending. Lean checks the common shift, the sum given Parseval, the local algebra and exact evaluation given transcendence. The physical model and graph reconstruction are on paper.

A number-theory distinction matters here. A [Kontsevich–Zagier period](https://hexagonmath.org/2612.01765v2) is an integral-defined number. Periodicity of an orbit is a different property. The inverse proof uses transcendence alone. It needs no claim about which transcendental numbers are periods.

[[The inertia of information]] · [[Paper XLVIII One symmetric tensor on every tree]] · [[Paper library]]
