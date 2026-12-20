# Algebraic irrationals from arithmetic feedback

*[[Paper XVII The geometry of arithmetic memory]] · [Sections 2–4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvii-emergence.pdf#page=2)*

Fix a prime $p$, an integer seed $(1,p)$ and two quadratic maps

$$
T_0=(x^2,y^2),\qquad T_1=(px^2,y^2).
$$

Write $a=v_p(x)$ and $b=v_p(y)$. Choosing bit $i$ sends them to $(2a+i,2b)$. Hence the normalized valuation of the gcd is $a/b$, the binary prefix written so far. It always lies in the interval from zero to one. At each step the current prefix determines the next comparison.

## How to obtain a square root

Choose the second operation if

$$
(2a+2b+1)^2\le8b^2.
$$

This integer test asks whether the midpoint of the current interval lies below $\sqrt2-1$. The successive fractions start at $0/2,1/4,3/8,6/16,13/32$. Thus the limit is $\sqrt2-1$. Multiply the initial pair by $p$ to add one to the limit. In the scaled orbit with valuations $(A,B)$ use $a=A-B/2$ and $b=B/2$ in the test. The result is exactly $\sqrt2$.

## What an extension changes

Fix a real number field $K$ and allow finitely many polynomial sign tests on the two valuations, of total degree at most $D\ge1$ over $K$. The controller may have finitely many internal states and fixed congruence tests. It cannot use an outside clock or additional growing registers. Then the attainable rates from the original seed are exactly

$$
\{\alpha\in[0,1]:[K(\alpha):K]\le D\}.
$$

For necessity divide each comparison by $b$ to the power of its degree and let the slope converge. Unless a leading form vanishes at the limiting direction, signs stabilize and the word eventually repeats. For sufficiency isolate a simple real root, select a finite initial interval and use the defining polynomial at successive midpoints. Clearing the denominator preserves degree.

A linear comparison over the rationals cannot generate $\sqrt2-1$ here. Over $\mathbb Q(\sqrt2)$ it can, with the real embedding specified. The quadratic integer test avoids a square-root constant. Extending a local valuation field alone still gives rational values on individual algebraic elements after normalization.

## What about Euler's number?

At step $n$, recover $n$ from $b=2^n$. Take $M=2(n+1)$. The midpoint denominator $2b$ divides $M!$. The factorial sum through term $M$ is less than $1/M!$ below $e$. Thus it decides the comparison to $e-2$ exactly on that grid. It takes a growing calculation, outside the finite polynomial test model. Shifting the seed by two powers of $p$ and undoing the shift in the test gives $e$.

The input here is a finite algorithm specifying a target. Compare the infinite input in [[A Cantor set of arithmetic growth rates]] and the autonomous clock in [[A tensor that reads its own clock]]. The unguarded case of a fixed polynomial tensor producing an algebraic irrational normalized content rate from ordinary integer data remains open in this programme.
