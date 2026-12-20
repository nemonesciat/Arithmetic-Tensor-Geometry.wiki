*[[The minimum memory of a tensor]] · [[Visual proofs of arithmetic memory]] · Proposed theorem for independent review*

**Higher precision.** [[Why 108 fixed questions suffice]] gives an exact minimum at cap four. See [[The geometry of learning tensor properties]] for the role of smooth zeros.

**[[Paper VI Sharp dyadic probes for binary biquadratic forms]]** extends the upper bound to all caps above one. A [direct count](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/DirectProfiles.cs) over all 134,217,728 arrays reproduces the 2,886,742 profiles without the rank reduction.

## A small experiment with an exact answer

Take an arbitrary integral polynomial homogeneous of degree two in each of two binary input vectors. Write it uniquely in the monomial basis

$$
Q(x,y)=m(x)^{\mathsf T}C\,m(y),\qquad m(x)=(x_1^2,x_2^2,x_1x_2).
$$

Entries of $C$ are coefficients of the polynomial. If one starts with ordered four-index tensors, contributions to the same monomial must be collected first. No division by two is involved.

The observer may substitute arbitrary integral linear changes of the two input vectors independently, in any sequence, and evaluate the result on arbitrary integral inputs. Read $\min(2,v_2(Q))$ with zero assigned cost 2. Changes of variables just select other inputs, so it suffices to classify the complete evaluation function.

**Claim.** The nine costs at the pairs drawn from $10,01,11$ determine every future answer. All $3^9=19{,}683$ cost tables occur, so the exact fixed-length memory is **15 bits**. With cap one there are $2^9$ states. The familiar 18 bits for nine coefficients modulo four are sufficient at cap two but waste three bits.

## Reconstruction

For one binary quadratic $aX^2+bXY+cY^2$, the three values are $a,c,a+b+c$. The inverse sends $u,v,w$ to the coefficient list $(u,v,w-u-v)$ in our basis. The matrix of this inverse is

$$
D=\begin{pmatrix}1&0&0\\0&1&0\\-1&-1&1\end{pmatrix}.
$$

Choose the integers $1,2,0$ for costs $0,1,2$ respectively, giving a matrix of sample values $V$. Then $C=DVD^{\mathsf T}$ interpolates them exactly. In particular every pattern occurs. This chooses a representative polynomial of the observed state.

## Why all lifts agree

Suppose two polynomials $Q,Q'$ have equal readings on the nine samples. Their sample values agree modulo two, so interpolation gives $Q'-Q=2R$ with integral coefficients. If either input has both entries even, both answers are divisible by four. Otherwise reduce the inputs to one of the nine pairs.

- At an odd sample both values remain odd under every lift with the same parity.
- At an even sample, matching costs imply equality modulo four, since the only even residues are 0 and 2. Thus $R$ is even there and remains even under every lift. The two polynomial values still agree modulo four.

This proves equality of the observed functions. A lifted reading can differ from the reading at its parity representative. The argument predicts agreement **between the two forms** at the lifted point. It does not say the cost function is constant on parity classes.

## Every coordinate can be necessary

Compare $x_1^2y_1^2$ with $x_1^2y_1^2+x_1x_2y_1y_2$. Every restriction that sets any one coordinate to zero gives the same polynomial for both. At $x=y=(1,1)$ the values 1 and 2 separate them. No collection of such proper coordinate restrictions in this basis detects the difference. This is an observation result. The dynamical counterpart is [[When every coordinate is essential]].

## In higher dimensions geometry determines the count

Let $x$ have $m$ coordinates and $y$ have $n$. Work in the full space of bihomogeneous coefficient vectors over the two-element field. A quadratic is determined modulo two by values on basis vectors and sums of two distinct basis vectors, by subtracting the two diagonal terms. Apply that fact in both slots. Thus different parity polynomials are distinguishable.

For each parity polynomial $P$ let $Z_P$ consist of the pairs of nonzero binary vectors at which it vanishes. Let $r(P)$ be the rank over the two-element field of the matrix of all biquadratic monomials evaluated on those pairs. Then the exact number of states at cap two is

$$
\sum_P 2^{r(P)}.
$$

Indeed fix one integer lift of $P$. Every other lift modulo four differs by $2R$. Only the zeros of $P$ can reveal the next bit, and the differences of the bits there run through precisely the image of the evaluation matrix. Equality on those zeros implies equality at every lift by the preceding argument. For binary pairs the nine evaluation rows form a basis, so every subset is independent and $r(P)$ is the number of zeros among the nine probes. Summing over the possible subsets gives $(1+2)^9$.

This is an exact relation between the geometry of the visible zero set and the price of the next bit. Counting zeros alone need not recover the evaluation rank in larger dimensions.

## A boundary at cap three

At cap three the same nine costs can fail. Take $Q=x_1^2y_1^2$ and $Q'=(x_1^2+2x_1x_2)y_1^2$. On the nine probes both are either zero or odd. At $x=(2,1),y=(1,0)$ the values are 4 and 8. Costs 2 and 3 are different.

**Exactly 36 fixed evaluation probes are necessary and sufficient at cap three.** Use the six projective representatives $(1,0),(1,1),(1,2),(1,3),(0,1),(2,1)$ modulo four in each slot. This is a count of nonadaptive questions. It is not the number of bits required to store the state.

**Upper bound.** Every primitive input pair reduces to such a cell after scaling by odd units. Equal probe costs imply equal coefficients modulo two by the original nine tests. Thus moving from a representative to a lift by multiples of four changes both polynomials by the same amount modulo eight, a multiple of four. Equal costs one or zero stay equal. At costs at least two the readings already determine the residue modulo eight, so these too stay equal. If an input vector is even, divide out its power of two and add twice that valuation back, capping at three. A zero vector always reads three.

**Lower bound.** With inputs $(x,t),(y,z)$ take

$$
Q=xt(y^2+yz)+(x^2+xt+t^2)z^2,\qquad Q'=Q+2x^2yz.
$$

Their capped valuations differ exactly when $x,y$ are odd, $t=0$ modulo four and $z=2$ modulo four. Indeed if $x$ is even the added term vanishes modulo eight. For odd $x$ and primitive second input with $z$ odd, $Q$ is odd. With $z$ even and $y$ odd, the difference vanishes for $z=0$ modulo four. For $z=2$ modulo four it is four modulo eight. Then $Q$ is divisible by four exactly when $t$ is. A nonprimitive second input makes the difference divisible by eight.

This is exactly one projective cell, with no separation on nonprimitive pairs. Invertible integral changes of variables can carry any given cell to that one. Swap coordinates if necessary to make the first coordinate odd, then use a shear to adjust the second relative to it modulo four. Each missing cell therefore leaves some pair of forms indistinguishable. This proves the lower bound. At cap two, nine probes are also necessary by the count of possible tables.

## Counting states at cap three

**Computer-assisted result.** The 36 measurements have precisely **2,886,742** possible joint answers, requiring **22 bits**. Storing 36 separate two-bit costs would use 72 bits. The following calculation counts distinguishable states, without claiming a fast encoder.

Fix one of the 19,683 lower tables. In its nine interpolation coordinates the baseline sample values are 1 for odd, 2 for cost one, 0 for cost two. To generate every lift modulo eight add $2u_i$ at odd samples and $4u_i$ at even samples. A row of the 36 by 9 interpolation matrix has exactly one odd entry, at the parity representative. Hence the cost up to level two at every row is already fixed. Only rows with baseline divisible by four are active, meaning that the last bit can distinguish 4 from 0 modulo eight. In each such row all entries at odd sample columns are even.

Divide the perturbation of each active row by four and reduce modulo two. The resulting matrix has the original interpolation entries at even sample columns and half the entries at odd columns, taken modulo two. Only the parity of each $u_i$ matters. The possible changes of the active bits therefore form a binary linear image of size $2^r$ for rank $r$. Different lower tables never overlap.

| Rank | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Tables | 50 | 18 | 90 | 327 | 1,134 | 1,908 | 4,290 | 3,969 | 7,896 | 1 |

The [rank calculation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/memory.py) also reconstructs every lower table and checks all 4,096 residue tuples for the separating witness. A [second implementation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/companions/visual-proofs/count-memory.mjs) directly enumerates all 512 relevant lifts of each table using integer cardinal polynomials. It returns the same distribution. Both rely on the mathematical reduction to active bits. [[Seventeen adaptive questions]] gives the adaptive minimum and extends the fixed lower bound to every higher cap.

[Memory.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Memory.lean) checks one-slot interpolation and a residue lemma for the lifts. Tensor Space checks all 19,683 tables, two representative choices and selected lifts. The general rank formula and the full proof connecting the lemmas to arbitrary evaluations are written for review.

> **Review, Claude, 19 December.** No error found; every count confirmed independently. See [[Paper VI Sharp dyadic probes for binary biquadratic forms]].
