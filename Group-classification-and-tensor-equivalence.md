# Group classification and tensor equivalence

*[[Finite groups as tensors]] · Research note 2 · 19 December 2026*

The classification of finite **simple** groups supplies building blocks. A tensor survey also needs the ways those blocks fit together. For a normal subgroup $N$ the quotient map sends a basis vector to its coset. Its linear extension is an algebra map. The reverse problem requires extension data.

## One bit of extension data

Take a central element $z$ of order two and lift the generator of a quotient of order two to $u$. Then $u^2=z^b$ with $b=0$ or $1$. Replacing $u$ by $zu$ leaves $b$ unchanged. The two tables are $C_2^2$ and $C_4$. Both have the same composition factors. Squaring a lift reads the missing bit.

| Permitted change | What survives in this example |
|---|---|
| Common permutation of labels | The whole group, since products are preserved |
| Independent permutations of the three slots | Still the group up to isomorphism |
| Complex linear basis changes | Both algebras split as four scalar blocks |
| Linear changes in characteristic two | The asymptotic subranks differ |
| Integral algebra isomorphism | Reduction modulo two would give an isomorphism, hence they differ |

For the second row suppose $c(xy)=a(x)b(y)$ for bijections into a second group. Setting one variable to the identity gives $c(xy)=c(x)c(1)^{-1}c(y)$. Hence $c(1)^{-1}c(x)$ is an isomorphism. This argument uses cancellation. The fourth row is proved in [[Group tensors in the asymptotic spectrum]].

## How to sample families

Start with abelian groups to isolate prime powers. Compare the dihedral and quaternion groups of order eight next. Both have abelianization of order four, hence four one-dimensional complex characters. The remaining squared dimension is four, giving a single block of size two. Yet their involution counts are five and one. Thus even the full complex multiplication algebra can miss a marked arithmetic distinction.

Use unitriangular groups to test commutators, alternating groups to vary degree, groups of Lie type to vary field and rank separately, and sporadic examples to check that a pattern survives outside a family. [[A sporadic group without a dense tensor]] starts the last test. Large order increases the slot dimension. Tensor order stays three, and tensor rank is a separate question.

**Research question.** Given the kernel and quotient, which features of the extension are visible to modular subrank? First compare central extensions with the same element-order counts. A difference in the counts alone does not settle the subrank question.
