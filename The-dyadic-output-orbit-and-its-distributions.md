# The dyadic output orbit and its distributions

*Paper XI · [Draft 2, sections 10–11](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xi-feedback.pdf#page=10) · [[Generated and encoded transcendence]]*

Set $P=(X(X-Y),2Y(X+2Y))$. Change its output by an arbitrary invertible two-by-two dyadic integral matrix $g$ and feed that pair of outputs back into the same rule. The new draft classifies the output growth of **every such choice** using $g$ modulo four.

| Growth of occupied bins | Exponent | Transcendental prevalence | Shannon entropy per digit | Classes in $\mathrm{SL}_2(\mathbb Z/4)$ |
|---|---:|---:|---:|---:|
| Linear | 0 | 0 | 0 | 16 |
| Fibonacci | 0.69424… | 1 | 2/3 | 8 |
| Tribonacci | 0.87915… | 1 | 3/4 | 8 |
| Maximal | 1 | 0 | 0 | 16 |

The Fibonacci and Tribonacci exponents are base-two logarithms of the positive roots of $x^2=x+1$ and $x^3=x^2+x+1$. Sample primitive dyadic inputs from normalized Haar measure. The exponent measures how many bins are possible. Shannon entropy measures how uncertain the bin is under this sampling rule. Prevalence asks which part of the input measure gives a transcendental rate.

## A decision using two digits

Let the rows of $g$ be $(a,b),(c,d)$. If $c$ is even, growth is maximal. Otherwise compute $z=a/c$ modulo four.

- For $z=0$ growth is Fibonacci.
- For $z=2$ growth is linear.
- For odd $z$ growth is linear if $(z-1)/2+d$ is even and Tribonacci otherwise.

This tests the image of infinity and the next residue direction. The first-step common valuation agrees for every choice of output. The next visit is where the dynamics can diverge.

## The new return scheme

In the Tribonacci case take the section of even input ratios $X/Y$. Each return covers the whole section. The three branches have disjoint interiors in rate space.

| Corrections | Length | Probability | Action on remaining rate $s$ |
|---|---:|---:|---|
| 2 | 1 | 1/4 | $1+s/2$ |
| 2, 0, 1 | 3 | 1/4 | $9/8+s/8$ |
| 1, 1 | 2 | 1/2 | $3/4+s/4$ |

The number of words stopped at a requested precision satisfies a three-term recurrence. The return choice has entropy 1.5 bits and consumes two digits on average, explaining the entropy rate 3/4. Section 10 proves the bounded-overlap step needed to pass from address entropy to bin entropy.

## Products and sampling

For the rotation $S=(P_2,-P_1)$, two pure copies already attain every fractional rate. With independent primitive Haar sampling the resulting distribution is singular for every fixed finite number of copies. Nevertheless these distributions converge weakly to uniform measure as the number of copies grows. Section 11 proves this by passing to a stationary binary Markov chain, then studying convolution on the circle.

For any two maps in the output orbit their polarized tensor product preserves matrix rank over the dyadics. In split coordinates a rank drop from two to one would require a nonzero solution to $u^2+v^2=6(s^2+t^2)$, excluded by reduction modulo 16 after primitive scaling. Full-rank starts for the square of $S$ therefore remain full rank and reach every finite-precision bin by continuity and density. Exact attainment of every rate by those starts remains open.

[Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/orbit.py) · [Lean identities](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/FeedbackSpectrum.lean) · [[Paper XII Comparing tensor powers under embeddings that preserve iteration]]
