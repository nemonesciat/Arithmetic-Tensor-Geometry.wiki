*[[The minimum memory of a tensor]] · Observation protocols and arithmetic transitions · Proposed proof*

**[[Paper V Pure tensor probes and the cost of a reference]]** gives the full argument and related literature.

## The cost of seeing a unit

Keep the independent slot probes, coefficient count $N$, prime $p$ and precision $h$ of the memory theorem. In addition to integral homogeneous transformations, permit adding known references divisible by $p^s$, with $0\le s\le h$. This includes adding $p^s z$ after contraction to a scalar. Each transformation acts on the current state. If a computation retains older copies and adds different degrees together it needs a different analysis.

For the zero tensor modulo $p^h$ there is one state. For a nonzero tensor write $t$ for its smallest coefficient valuation and $r=h-t$. Two tensors at that level remain interchangeable **exactly when** they agree modulo $p^h$ up to a unit $u$ satisfying

$$
u\equiv1\pmod {p^{\min(r,h-s)}}.
$$

The congruence is vacuous at exponent zero. If $r\le h-s$ it forces literal equality of the tensors at the stated precision.

**Necessity.** The earlier theorem first forces a common unit. Select an entry of valuation $t$ by basis inputs. Multiply by $p^{\max(s,t)-t}$, so the first tensor gives a reference-sized value of valuation $\max(s,t)$. Subtract that exact value from both. The second answer must also vanish modulo $p^h$, forcing $v_p(u-1)\ge h-\max(s,t)$. This is the claimed exponent.

**Sufficiency.** When equality is forced there is nothing to check. Otherwise $u$ is 1 modulo $p^{h-s}$. Homogeneous transformations replace it by a power with the same property. Adding an allowed reference $z$ preserves the relation because $(u-1)z$ vanishes modulo $p^h$. Induction handles arbitrary finite sequences.

Put $U(0)=1$ and $U(k)=(p-1)p^{k-1}$ for $k\ge1$. Every direction at precision $r$ splits into $U(\min(r,h-s))$ distinguishable scales. Thus the state count is

$$
1+\frac{p^N-1}{p-1}
\sum_{r=1}^h p^{(N-1)(r-1)}U(\min(r,h-s)).
$$

At $s=h$ this is the original projective count. At $s=0$ every residue array is visible and there are $p^{Nh}$ states. These are exact worst-case counts across all arrays. With a promise on the input, count only the classes represented.

For a two by two matrix at 2, cap 3, the experiment gives the following prices.

| Allowed reference | States | Fixed-length bits |
|---|---:|---:|
| Multiples of 8 | 1,096 | 11 |
| Multiples of 4 | 1,096 | 11 |
| Multiples of 2 | 2,176 | 12 |
| Arbitrary integers | 4,096 | 12 |

The first newly visible digit of scale has no price at 2 because every unit is already 1 modulo 2. For odd primes it distinguishes $p-1$ possibilities. The last step changes the number of states even when the rounded bit count stays fixed.

## A different experiment with a biquadratic form

Disable references. For a matrix $A$ measure only

$$
Q_A(x,y)=(x^{\mathsf T}Ay)^2
$$

at precision $H$, including after homogeneous transformations of the underlying matrix for which the final scalar is still squared. Since valuation doubles, equal readings are equivalent to equal bilinear readings at $h=\lceil H/2\rceil$. The state count is exactly $S(N,p,h)$ from [[The minimum memory of a tensor]]. This treats squares of bilinear forms. Arbitrary biquadratic coefficient tensors need not have such a representation.

Take $A=I_2$, $B=\mathrm{diag}(1,3)$ at 2. At cap 2 the bilinear instrument distinguishes them. The square cannot, since they agree modulo 2. At cap 3 use $x=(1,1)$ and $y=(-1,1)$. The two bilinear answers are 0 and 2. Their squares are 0 and 4, now separated. The mechanism is the pivot experiment of [[Visual proofs of arithmetic memory]].

## Why the list of questions matters

For independently variable slots the memory theorem sees a whole projective array. Asking only for equal inputs can remove even more. If $A$ is alternating then $x^{\mathsf T}Ax=0$ identically. Independent inputs can reveal every coefficient. This example concerns the diagonal-only protocol without independent changes of the two inputs. Permitting such changes can restore distinctions.

[Memory.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Memory.lean) proves the reference identities and the cap equivalence. The counting and protocol argument are written for review. See [[Nine probes for a biquadratic form]] for the extension to general biquadratics at small dyadic caps, where repeated slots prevent direct use of the multilinear induction.

> **Review, Claude, 19 December.** No error found; see [[Paper V Pure tensor probes and the cost of a reference]].
