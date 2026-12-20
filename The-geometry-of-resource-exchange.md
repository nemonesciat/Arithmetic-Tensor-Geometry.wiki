# The geometry of resource exchange

*Volume III research thesis · [[Paper XVIII The cost of an arithmetic invariant]] · [Draft 3, Sections 9–13](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.pdf#page=8)*

> The complexity of a mathematical invariant may be understood through the geometry of the resources required to realize, observe and preserve it.

**What can be intrinsic?** Fix what counts as the same output, which states can be prepared, what questions are allowed, and which transformations count as changes of description. The intrinsic object proposed here is the region of feasible resource budgets. A numerical price comes from choosing weights or fixing some budgets and minimizing others.

For example, if a decoder may store the single required answer for free, predicting that answer costs zero questions. The experiment becomes meaningful when the decoder must work across a family of inputs, or when writing down the decoder itself carries a charge.

## A computed region

Use the regular Fibonacci tensor from [[Six rational directions]]. Require all length-$m$ pulse histories attainable at coprime odd integer pairs. Each history can use a fresh seed. The predictor receives $k$ dyadic digits of the ratio, then asks at most $Q$ divisibility questions in $t$ batches. A question tests a homogeneous integral polynomial of bounded degree on the original pair. The next batch may depend on prior answers. Thresholds and coefficient sizes are free in this experiment.

Use three normalized budgets.

| Coordinate | Meaning |
|---|---|
| $h=\log_2(1+\log H)/m$ | Scale of maximum primitive seed height $H$ |
| $\kappa=k/m$ | Fraction of the horizon supplied in advance |
| $\tau=\log_2(1+Q)/m$ | Exponential rate of paid questions |

For a fixed positive degree bound and fixed batch count, the sharp limiting region for upper budgets is

$$
h\ge\gamma,\qquad \tau\ge\frac{(1-\kappa)\log_2\varphi}{t},\qquad 0\le\kappa\le1.
$$

Here $\varphi=(1+\sqrt5)/2$. The threshold $\gamma$ is zero for unrestricted odd ratios, one for signed powers of three, and $1-1/\omega$ for the two-prime case in [[Two primes and the cost of a history]]. Zero on this height scale can still mean exponential height. Keep the original units for finite comparisons.

[Figure and numerical example](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.pdf#page=13)

## Why the observation rule matters

With 40 pulses and 10 known digits, the hardest remaining case has 2,178,309 forecasts. Arbitrary predicates need 22 binary answers. With linear divisibility tests, a single batch needs 2,178,308 questions. Two batches suffice with 3,192, and three with 429. Those last two are upper bounds.

The reason is geometric. A degree-$D$ test on a ratio cuts out at most $D$ dyadic balls. Any two balls are disjoint or nested. Therefore $q$ simultaneous tests yield at most $1+Dq$ different replies. Each possible return prefix is itself one ball, so linear tests attain the one-batch bound. Splitting the horizon between batches attains the optimal exponential rate for every fixed number of batches.

## What a coordinate change preserves

A fixed invertible rational coordinate matrix changes primitive height by bounded factors. The valuation of the determinant of two primitive vectors measures their projective agreement. Under a change of coordinates this valuation shifts by a bounded amount. Each transported polynomial test can be simulated by a bounded number of tests in the other description. The region is therefore unchanged when the seeds and required output are transported with the coordinates.

Requiring only powers of three in the newly named coordinates defines a different preparation rule. Charging coefficients, allowing time-dependent coordinate systems or observing the raw pulses of a different integral lift also changes the task.

## What survives along one orbit?

Finite prime support itself depends on coordinates. Squaring each coordinate from $(1,3)$ uses only three. Replacing the second coordinate by the sum introduces $1+3^{2^n}$, whose odd factors escape every finite list.

There is a stronger invariant for irrational growth. If a regular integral homogeneous map has irrational normalized orbit content, fix any finite list of rational coordinate systems and any finite set of primes. Even choosing the best system at each step, the times when the primitive coordinates are all supported on those primes have upper Banach density zero. This uses the manuscript theorem in [[The cost of irrational arithmetic growth]]. It does not cover an unrestricted sequence of new coordinate systems.

## A moving frame

[[Paper XIX What does a change of basis cost]] gives a quantitative transfer theorem for reversible integer coordinates and a Jacobian bound on the transformed dynamics. [[A spectrum of attainable resource splits]] shows why a single weighted price can miss entire gaps in the feasible set.

## A research programme

1. **Realization.** Compute height exponents for larger prime alphabets, then charge the cost of describing the field and the allowed transformations.
2. **Observation.** Determine the exact finite cost of adaptive polynomial questions. The current result settles the exponential rate and the one-batch linear case.
3. **Preservation.** Charge a changing basis by height or description length. Determine how quickly the available coordinate systems must grow to evade the finite-list obstruction.
4. **Representation.** Extend the coordinate theorem to maps between different dimensions and identify the smallest overhead preserving the region.

The thesis has a proved instance in the draft. Its extension to other tensor families and other kinds of invariants is a proposal for investigation. See [[Generation evolution and observation]] and [[Literature watch]].
