# Open regions of transcendental growth

*Paper X · Review draft 3 · [Sections 7–8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf) · [[Generation evolution and observation]]*

**Can a finite number of input digits force transcendence for every continuation?** Yes. In a nine-coordinate quadratic example, knowing just the residue of each input modulo four suffices at the point $(1,2,2,0,\ldots,0)$. The topology is dyadic and every coordinate can vary.

For a comparison with the same rate produced by an entire binary address, see [[Generated and encoded transcendence]]. In the regular ternary quadratic case [[Binary returns in a ternary quadratic]] finds a compact coding set.

## The three-coordinate rule

Fix a prime $p$ and $d=k+1\ge3$. Take a numerical triple in the $p$-adic integers or three linear forms in $r$ variables. Use ordinary valuations or minimum coefficient valuations respectively. Define

$$
H_i(x)=x_i(p x_i^k+x_{i-1}^k),\qquad R_d(x)=\lim_n d^{-n}\min_i v((H^{\circ n}x)_i).
$$

The index is cyclic. The map has no common nonzero zero in characteristic zero. A zero coordinate forces the next one to vanish. With full support the three equations imply $(-p)^3=1$.

| Input | Rate |
|---|---|
| All rows nonzero, orders unequal somewhere | Liouville |
| All orders equal and finite | Common order |
| One or two rows missing | Rational |
| All rows zero | Infinite |

The key is separation. The orders $1+kv_i$ and $kv_{i-1}$ differ modulo $k$. Even dependent inputs give the exact update

$$
v_i'=v_i+\min(1+kv_i,kv_{i-1}).
$$

For unequal finite orders, subtract the minimum and rotate to $(0,h,c)$ with $c>0$. Each step with $h>0$ lowers $h$ by one and adds $\min(kc,kh-1)$ to $c$. At zero the gaps rotate to $(0,c,1)$. The minimum becomes $dM+1$ at ordinary steps and $dM$ at ties.

A phase starting with $h=B$ increases the last gap by at least one per step. In its first half the increments are at least $1,2,3,\ldots$. Thus successive phases grow at least quadratically once large and increase strictly even when small. The base-$d$ expansion has ones with increasingly sparse zeros. Truncation at those zeros gives unbounded rational approximation orders. With a missing row the cycle breaks and the minimum eventually follows $M'=dM+1$.

## Geometry and cost

The entire Liouville region is open. Its boundary consists of triples with at least one zero row. Both the rational and Liouville sets contain open balls, making each Zariski dense. A finite list of polynomial equalities and their negations cannot distinguish them.

For a Liouville start put $D=\max v_i$. Knowing all coefficients modulo $p^{D+1}$ preserves every order. Modulo $p^D$ one can erase a maximal row. This gives an **exact uniform input precision**, distinct from the cap on output readings in [[The first visible digit of a perturbation]].

Under normalized product Haar measure put $q=p^{-r}$. Each row has order $j$ with probability $(1-q)q^j$. Subtracting the sum of their cubes gives

$$
1-\frac{(1-q)^3}{1-q^3}.
$$

For numerical triples at two this is $6/7$. This statistic belongs to the three-coordinate family.

## A quadratic tensor

Take $d=4$. Set $U(x)=(a,b)$ where $a_i=x_i^2$ and $b_i=x_ix_{i-1}$. Define $V_i(a,b)=p a_i^2+b_i a_{i-1}$. Thus $VU=H$. The quadratic rule on independent blocks is

$$
Q(x,y)=(V(y),U(x)),\qquad R_Q(x,y)=\min(R_4(x),R_4(V(y))/2).
$$

The formula follows by separating even and odd iterates and using the squares in $U$ to double content. With all six entries of $y$ divisible by $p$, the second term is at least one. Orders $(0,1,1)$ for $x$ give a Liouville rate at most $1/3$. Orders $(0,0,0)$ give zero.

This quadratic map has nontrivial zeros. A regular ternary quadratic example on an open set of numerical inputs remains a target. Openness for the original projected group square in [[Paper X Arithmetic instability under a fixed cyclic mask]] also remains open.

[Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/OpenGrowth.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/regions.py) · [[A Cantor set of arithmetic growth rates]]
