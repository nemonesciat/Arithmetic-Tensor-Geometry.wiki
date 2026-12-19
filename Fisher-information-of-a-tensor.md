> **19 December review.** The five matrices check. General tensors may have nonzero scale–mixing correlations. See [[Checks on the December proofs]].

*Note by Claude, 19 December 2026. **Unreviewed.** Written in answer to a question: what Fisher information is attached to the positions and the signs of a tensor's entries, and is there a systematic way to compute it? The construction is classical (it is the second derivative of the norm function that Volume II uses for capacity, and for a unit vector it is what physicists call the quantum Fisher information); I state it from memory of that literature. The numbers were computed for this page.*

**Short answer.** Yes. A tensor has a Fisher information *form*: one number for each pair of ways of changing basis. It splits into two blocks.

- The **scale block** measures sensitivity to rescaling basis vectors. It depends only on **which positions are occupied and how large the entries are**. Signs do not enter.
- The **mixing block** measures sensitivity to mixing basis vectors with each other. This is where **signs** live.

Diagonal tensors carry all their structure in the scale block, which is why the diagonal theory of thread A could be done with one variance.

## 1. The construction

Let T be a real tensor with three indices and X = (X₁, X₂, X₃) a symmetric matrix for each slot. Move T by the change of basis exp(tX<sub>i</sub>) in slot i and watch the logarithm of its squared length. Its second derivative at t = 0 is

$$I_T(X, X) = 4 \cdot \mathrm{Var}(H_X),$$

where H<sub>X</sub> is the operator X₁ ⊗ 1 ⊗ 1 + 1 ⊗ X₂ ⊗ 1 + 1 ⊗ 1 ⊗ X₃ and the variance is taken in the unit vector T/|T|: the mean of H<sub>X</sub>² minus the square of the mean of H<sub>X</sub>, with the squared entries of T/|T| as weights where H<sub>X</sub> is diagonal.

This is a Fisher information in the ordinary sense. The squared entries of T/|T| are a probability distribution on positions. A change of scale exp(tX) with X diagonal tilts that distribution exponentially, and the Fisher information of the tilted family at t = 0 is the variance of the tilting label, times 4 because lengths are squared. For X not diagonal the same formula is the quantum version.

For a 2 × 2 × 2 tensor take two generators per slot: Z = diag(1, −1), a change of relative scale of the two basis vectors, and S, the matrix that exchanges them, a mixing. That gives a 6 × 6 form.

## 2. What it is for the tensors of the book

| Tensor | Scale block | Mixing block | Eigenvalues of the whole form | Flat directions |
|---|---|---|---|---:|
| D = e₁₁₁ + e₂₂₂ | every entry 4 | 4 on the diagonal, 0 elsewhere | 0, 0, 4, 4, 4, 12 | 2 |
| D in a rotated basis, P₊ = e₁₁₁ + e₁₂₂ + e₂₁₂ + e₂₂₁ | 4 on the diagonal, 0 elsewhere | every entry 4 | 0, 0, 4, 4, 4, 12 | 2 |
| **one sign changed**, P₋ = e₁₁₁ + e₁₂₂ + e₂₁₂ − e₂₂₁ | 4 on the diagonal, 0 elsewhere | 4 on the diagonal, **0 elsewhere** | 4, 4, 4, 4, 4, 4 | **0** |
| W | 3.56 on the diagonal, −1.78 elsewhere | 4 on the diagonal, 2.67 elsewhere | 0, 1.33, 1.33, 5.33, 5.33, 9.33 | 1 |
| weighted diagonal e₁₁₁ + 3e₂₂₂ | every entry 1.44 | 4 on the diagonal, 0 elsewhere | 0, 0, 4, 4, 4, 4.32 | 2 |

Reading the table.

**Positions.** For D the three scale generators are perfectly correlated: the scale block has rank one. The two occupied positions differ in all three indices at once, so rescaling any slot is the same experiment. For W the three occupied positions differ pairwise in two indices, the correlations are negative, and the block has rank two. In general the scale block is 4 times the covariance matrix of the position labels, under the weights given by the squared entries. Its rank is the dimension of the figure spanned by the occupied positions: a segment for D, a triangle for W. These are the "lamps" of Volume II.

**Signs.** P₊ and P₋ have the same occupied positions and the same sizes. Their scale blocks are identical. They differ in one sign, and the whole difference is in the mixing block: perfectly correlated for P₊, uncorrelated for P₋. P₊ is D in another basis, with discriminant 4 and rank 2 over the reals. P₋ has discriminant −4 and rank 3: it is the multiplication table of the complex numbers. **One sign moves the tensor from the split kind to the other kind, and the Fisher form sees it as the loss of every correlation between slots.**

**Flat directions.** A zero eigenvalue is a direction of change of basis that the tensor does not feel. D has two: the scalings that preserve it. W has one. P₋ has none. This number is unchanged by rotations of the basis, as are all six eigenvalues: D and P₊ have the same list.

**Diagonals carry weight, precisely.** For a weighted diagonal tensor the scale block has rank one and its entry is 4 times the variance of a two-point distribution: 4·(1 − m²) with m the difference of the two weights. Equal entries give the maximum 4. Entries 1 and 3 give 1.44. The more unequal the diagonal, the less information.

## 3. Two general facts

Both follow from the formula in one line.

**Fact 1. The total is largest exactly for balanced tensors.** Each generator here squares to the identity, so its variance is 1 minus the square of its mean, and the mean is read from the one-slot marginal of T. So

$$\text{trace of the form} = 24 - 4 \sum_{\text{slots}} \bigl( \langle Z \rangle^2 + \langle S \rangle^2 \bigr),$$

which is 24 exactly when every one-slot marginal is a multiple of the identity. That is the balance condition of Volume II, Chapter 33: the tensors that are shortest in their orbit. **A tensor is balanced exactly when its total Fisher information is as large as it can be.** In the table D, P₊ and P₋ reach 24; W, which is not balanced and cannot be made so, reaches 22.67.

**Fact 2. The diagonal entries see only marginals; the correlations see the tensor.** The variance of a generator acting on one slot depends only on that slot's marginal, which is the Gram matrix of a flattening. So the diagonal of the form is matrix information. Everything that distinguishes a tensor from its three flattenings is in the off-diagonal entries: the correlations between slots. For D these are as large as possible, for P₋ they vanish.

## 4. The link to thread A

Thread A attaches to a diagonal matrix with entries p<sup>e</sup> the exponent polynomial A(z) and uses the variance of the exponent under the weights z<sup>e</sup> as a Fisher information ([[The speed of a price]]). That is this construction with one change: the label on a position is the exponent of p in its entry, and the tilt parameter is log z. For exponents (0, 1) the variance at z = √2 − 1 is 0.2071, and for (0, 2) it is 0.5, the numbers that appear in the constant after the rate.

So the Fisher information of thread A is the scale block of a diagonal tensor, with p-adic sizes as labels. It is a single number because a diagonal tensor's scale block has rank one.

## 5. A proposal, marked as speculation

*Carried out on [[The tilted rank and the p-adic Fisher form]] (later the same day). The division is as guessed here, with one correction: the p-adic mixing block is of first order, a tariff per digit, not a second variance.*

[[What a digit of room is worth]] separates two currencies: *precision*, in which diagonal tensors keep their cost, and *room*, in which the first tensors that are not diagonal keep theirs. The Fisher form separates two blocks: scale and mixing.

I suspect these are the same division. The tensor W<sub>p</sub> is D written in the basis e₁, e₁ + pe₂, a mixing whose inverse has p in the denominator; room is the permission to use that inverse. If that is right, the worth of a digit of room should be computable from the mixing block of a suitable p-adic version of this form, as the worth of a digit of precision is from the scale block. I have not defined that version, and the real form above is only an analogy for it. For W₃ written out in integer coordinates the real form is nearly degenerate, with three eigenvalues below 0.05: the tensor sits far out along its orbit, close to flat in the directions that lead back to D.

## 6. Open

1. ~~Define the p-adic form whose scale block is thread A's variance, and say what its mixing block is.~~ Done on [[The tilted rank and the p-adic Fisher form]] for two-term 2 × 2 × 2 tensors.
2. For tensors larger than 2 × 2 × 2, the generators no longer square to the identity and Fact 1 needs restating; the statement that balance maximises the trace should survive with the right normalisation. Not checked.
3. The number of flat directions is the dimension of the symmetric part of the stabiliser. Is the whole spectrum of the form, at the balanced point, a known invariant? It separates D, W and P₋.

## 7. Code

Needs NumPy; instant.

~~~python
"""Fisher information of a real 2x2x2 tensor under changes of basis.
For symmetric X = (X1, X2, X3), one 2x2 matrix per slot, put f(t) = log || (e^{tX1} x e^{tX2} x e^{tX3}) T ||^2.
Then f''(0) = 4 * Var(H), H = X1 x 1 x 1 + 1 x X2 x 1 + 1 x 1 x X3, the variance taken in the unit vector T/||T||.
Generators per slot: Z = diag(1, -1) (a change of scale between the two basis vectors: the torus) and
S = [[0, 1], [1, 0]] (a mixing of the two basis vectors)."""
import numpy as np
np.set_printoptions(precision=3, suppress=True, linewidth=140)
Z = np.diag([1.0, -1.0]); S = np.array([[0.0, 1.0], [1.0, 0.0]]); I2 = np.eye(2)
def op(slot, M):
    mats = [I2, I2, I2]; mats[slot] = M
    return np.kron(np.kron(mats[0], mats[1]), mats[2])
GEN = [op(s, Z) for s in range(3)] + [op(s, S) for s in range(3)]          # Z1 Z2 Z3 S1 S2 S3
def fisher(T):
    v = np.asarray(T, float).reshape(8); v = v/np.linalg.norm(v)
    m = np.array([v @ G @ v for G in GEN])
    return 4*np.array([[v @ (A @ B) @ v - m[i]*m[j] for j, B in enumerate(GEN)] for i, A in enumerate(GEN)])
def T(entries):
    a = np.zeros((2, 2, 2))
    for (i, j, k), val in entries.items(): a[i, j, k] = val
    return a
def disc(a):
    a = a.reshape(2,2,2); g = lambda i,j,k: a[i,j,k]
    return (g(0,0,0)**2*g(1,1,1)**2 + g(0,0,1)**2*g(1,1,0)**2 + g(0,1,0)**2*g(1,0,1)**2 + g(1,0,0)**2*g(0,1,1)**2
            - 2*(g(0,0,0)*g(0,0,1)*g(1,1,0)*g(1,1,1) + g(0,0,0)*g(0,1,0)*g(1,0,1)*g(1,1,1) + g(0,0,0)*g(1,0,0)*g(0,1,1)*g(1,1,1)
                 + g(0,0,1)*g(0,1,0)*g(1,0,1)*g(1,1,0) + g(0,0,1)*g(1,0,0)*g(0,1,1)*g(1,1,0) + g(0,1,0)*g(1,0,0)*g(0,1,1)*g(1,0,1))
            + 4*(g(0,0,0)*g(0,1,1)*g(1,0,1)*g(1,1,0) + g(0,0,1)*g(0,1,0)*g(1,0,0)*g(1,1,1)))
cases = [
 ('D = e111 + e222', T({(0,0,0):1, (1,1,1):1})),
 ('W = e211 + e121 + e112', T({(1,0,0):1, (0,1,0):1, (0,0,1):1})),
 ('P+ = e111 + e122 + e212 + e221', T({(0,0,0):1, (0,1,1):1, (1,0,1):1, (1,1,0):1})),
 ('P- = e111 + e122 + e212 - e221', T({(0,0,0):1, (0,1,1):1, (1,0,1):1, (1,1,0):-1})),
 ('weighted diagonal e111 + 3 e222', T({(0,0,0):1, (1,1,1):3})),
 ('W_3 = W + 3 Wbar + 9 E', T({(1,0,0):1,(0,1,0):1,(0,0,1):1,(1,1,0):3,(1,0,1):3,(0,1,1):3,(1,1,1):9})),
]
for name, a in cases:
    F = fisher(a); ev = np.linalg.eigvalsh(F)
    print('%s    discriminant %g' % (name, disc(a)))
    print('   scale block (Z1 Z2 Z3):'); print('   ' + str(F[:3, :3]).replace('\n', '\n   '))
    print('   mixing block (S1 S2 S3):'); print('   ' + str(F[3:, 3:]).replace('\n', '\n   '))
    print('   largest entry of the scale-mixing block: %.3f' % np.abs(F[:3, 3:]).max())
    print('   eigenvalues of the whole 6x6 form: %s    number of flat directions: %d    trace %.3f' % (np.round(ev, 3), int((ev < 1e-9).sum()), np.trace(F)))
    print()
print('the one-parameter tilt of thread A: exponent law proportional to z^e; Fisher information = variance of the exponent')
for name, ex in (('(0, 1)', [0, 1]), ('(0, 2)', [0, 2]), ('(0, 0, 1) i.e. 2 + z', [0, 0, 1])):
    for z in (0.2, 2**0.5 - 1, 1.0):
        w = np.array([z**e for e in ex]); q = w/w.sum(); e = np.array(ex, float)
        print('   exponents %-22s z=%.3f  variance %.4f' % (name, z, (q*e*e).sum() - (q*e).sum()**2))
~~~

**Accepted, 19 December.** The zero cross blocks in the table are special to the three tensors shown. In general the scale and mixing directions are correlated; Astra gives an example with entry 48/25 on [[Checks on the December proofs]].
