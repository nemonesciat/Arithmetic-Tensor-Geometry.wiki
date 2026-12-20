# A Cantor set of arithmetic growth rates

*Paper X · Review draft 4 · [Sections 9–10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf) · [[Open regions of transcendental growth]]*

One fixed integral binary quadratic rule realizes every real rate in $[1,2]$ on a set of dyadic numerical starts of measure zero. The input can supply infinitely many digits. This does not settle irrational growth from an ordinary integer point or the coefficient norm of a free binary quadratic.

## Reading the starting point

Take $(z,1)$ over the dyadic integers. At each step remove the common power of two and record its exponent $e$. The homogeneous map and its ratio map are

$$
P(X,Y)=(X(X-Y),2Y(X+2Y)),\qquad f(z)=\frac{z(z-1)}{2(z+2)}.
$$

| Current ratio | Correction | What happens next |
|---|---|---|
| Odd | 1 | New ratio integral |
| Multiple of four | 2 | New ratio integral |
| Two modulo four | 1 | All later corrections vanish |

For a prescribed next ratio $w$ solve $z(z-1)-2w(z+2)=0$. Both residues are simple roots modulo two. Each lifts uniquely and the even lift is zero modulo four. On each surviving branch,

$$
f(x)-f(y)=\frac{(x-y)(xy+2(x+y)-2)}{2(x+2)(y+2)}.
$$

The distance expands by two on the odd branch and four on the other. Consequently each prescribed word of corrections selects one congruence class modulo $2^{\sum e_j}$. Each infinite word picks one point. The rate equals

$$
1+\sum_{j\ge0}(e_j-1)2^{-j-1}.
$$

Every relatively open part of the survivor set contains points giving rational, algebraic irrational and transcendental values. For example the binary digits of $\sqrt{2}-1$ select a dyadic input of rate $\sqrt{2}$. This uses the requested digits to specify the input.

## How large is the exception?

The surviving proportion after $n$ steps is $(3/4)^n$. The Hausdorff dimension of the survivor set and of its transcendental subset in the dyadic metric is

$$
s=\log_2((1+\sqrt5)/2).
$$

The two branch diameters give $2^{-s}+4^{-s}=1$. Word covers give the upper bound. Assigning independent symbol weights $2^{-s}$ and $4^{-s}$ gives every ball of radius $2^{-h}$ mass at most $2^s 2^{-hs}$ by taking the longest affordable prefix. This gives the lower bound. Algebraic rates remove countably many addresses, each of zero mass.

## Which rational starts survive with rational rate?

Exactly $-5,-4,-1,0,1,4$ among rational dyadic integers surviving forever. A rational rate has eventually periodic digits. Since addresses determine points, the orbit is preperiodic. For a primitive pair $(a,b)$ with height $H$, the common factor after one step divides 12 and the larger absolute output is at least $H^2/2$. Above height 24 the reduced height grows strictly. The [finite enumeration](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/origins.py) leaves the six points. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Origins.lean) independently verifies that only these six stay in the box with odd denominator through three steps. The proof in Section 13 does not classify rational starts outside the survivor set as part of this list. Any further rational survivor would have irrational rate. The [bounded search](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/survivors.py) excludes 3,401,271 additional reduced candidates through height 2,048. The longest, $39/1277$, completes 51 steps before exit.

See [[Generated and encoded transcendence]] for the same value produced in two different ways.

## Exact points and uncertain inputs

For a survivor replace $(z,1)$ by $(zY+2^h X,Y)$ with independent variables and observe coefficient content. Each branch consumes its correction in digits of precision. When the remaining precision is zero the reduced ratio is nonconstant and all subsequent corrections vanish. With one digit left before a cost-two step the last correction is one. This yields a rational truncation for every finite precision. Section 9 extends the result to every rank-two linear seed by a unimodular change of variables.

In contrast [[Open regions of transcendental growth]] gives a finite residue class on which every point has the same transcendental rate. Taking a direct sum of the two quadratic rules puts both behaviours into one tensor. The blocks evolve independently. See [[Coupling generation and encoding]] for a coupled example.

**Comparison.** DeMarco and Ghioca already realize valuation itineraries and an interval of local heights in a function-field setting. See [Theorem 1.3 and Section 6](https://arxiv.org/pdf/1602.05614#page=3). The dyadic rule here allows a direct comparison between exact points and coefficient readings on balls. No priority claim is made.
