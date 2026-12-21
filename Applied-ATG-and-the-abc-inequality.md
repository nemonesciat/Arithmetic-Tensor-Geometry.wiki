[[Applied arithmetic tensor geometry]] · [[The adelic comparison theorem]]

## Which position changed?

**External theorem.** For coprime positive integers $a+b=c$ and every positive $\varepsilon$, the [abc manuscript](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-abc-conjecture-December-11-2026/build/main.tex#L116-L141) gives an upper bound on $c$ by a constant depending on $\varepsilon$ times $\mathrm{rad}(abc)^{1+\varepsilon}$. [Formal check report](https://math.mit.edu/~drew/abc/).

**Exercise.** Choose independent vectors U and C. Test one position with a functional that sends C to one and U to zero. On all other positions use the opposite functional.

| Test | CUU | UCU | UUC |
|---|---|---|---|
| First position | 1 | 0 | 0 |
| Second position | 0 | 1 | 0 |
| Third position | 0 | 0 | 1 |

With $m$ positions the answer matrix has rank $m$. Its log rank grows like $\log m$. The exercise explains how one label can carry an increasing cost.

## The difficult step

The [arithmetic construction](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-abc-conjecture-December-11-2026/build/main.tex#L589-L650) would turn sufficiently many exceptional triples at separated heights into a way to mark a slot at bounded overhead. The summand choice is recorded at only one point. Estimating the positions separately would spend the logarithmic advantage.

The [decoder argument](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-abc-conjecture-December-11-2026/build/main.tex#L653-L672) prices a shared label after accounting for the costs of supplying the test and copying the answer. It must keep a positive multiple of $\log m$ after errors. The little table has no arithmetic errors and therefore cannot establish that step.

[Worked lesson and source map](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/number-theory.md#2-the-abc-inequality--who-knows-which-position-changed) · [Geometric price of a shared label](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/74721770dec7657b9aac2685872e6e8f51ac15bd/notes/applied-atg/triangle.md)
