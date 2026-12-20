# Predicting quadratic tensors modulo powers of two

[[Paper XXI Accessible invariants]] · Theorems 2 and 3

Symmetry of an integral bilinear tensor forces mixed coefficients in $F(x)=T(x,x)$ to be even. Modulo two the update is linear since bits square to themselves. For $j\ge1$,

$$
F(x+2^j u)-F(x)=2^{j+1}T(x,u)+2^{2j}F(u).
$$

One bit of agreement gains another bit at each step. To predict at time $N$ modulo $2^k$, compute parity at time $N-k+1$ by matrix powering and run the last $k-1$ steps directly. For shorter times iterate from the start. In particular modulo four only one final nonlinear step is needed.

## A harder question on the same orbit

Does a coordinate eventually stay zero? If it does not, some time between the state count and twice that count witnesses a nonzero output. The time fits in polynomially many bits. Fast prediction verifies it.

For hardness, independent prime-length cycles present every Boolean assignment infinitely often. A balanced circuit of depth $L$ checks a 3-CNF, scaling its Boolean signals by the recurrence $s'=2s^2$ from one. Its last layer carries $2^{2^L-1}$ times the answer. At precision $k=2^L$ the last digit is visible and the output eventually vanishes exactly for unsatisfiable formulas. This precision is polynomial because the depth is logarithmic.

## Why fixed precision differs

On lifted bits use the functions $2^{|S|-1}\prod_{i\in S}b_i$ for nonempty supports up to size $k$. A product of parities has the necessary divisibility after weighting. The same holds for the last nonlinear steps by expanding squares. Larger supports vanish. This gives a finite linear system of polynomial size for each fixed $k$. The certificate for checking its tail appears in [[Small factors and fixed tensor prediction]].

An arbitrary quadratic polynomial modulo two need not be the diagonal of a symmetric bilinear tensor. Dropping that hypothesis allows mixed terms and invalidates the linear argument.
