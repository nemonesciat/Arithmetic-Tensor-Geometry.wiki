# From a tensor to a representation

*[[Finite groups as tensors]] · Research note 1 · 19 December 2026*

What extra structure makes a tensor a representation? There are three answers, depending on what we allow to change.

## A multiplication table you can copy

Give each group element a basis vector. The tensor $T_G$ has entry one at $(g,h,k)$ exactly when $gh=k$, and zero elsewhere. Associativity equates two contractions,

$$
\sum_s T_{gh}^s T_{sj}^k=\sum_s T_{hj}^s T_{gs}^k.
$$

An identity slice acts on either side as the identity matrix. Each row and column is a permutation, so each equation for a missing factor has a unique solution. Together these tests on a one-output table characterize groups. Indeed the left and right inverses coincide by associativity.

Linearize a homomorphism $f$ by $F(e_g)=e_{f(g)}$. It preserves multiplication and intertwines left translations, $F L_g=L_{f(g)}F$. This gives a covariant functor into pairs consisting of a group and a representation. A morphism of pairs carries both $f$ and its intertwiner. In the other direction, any representation of the target restricts along $f$ to one of the source. These are different constructions.

There is a particularly useful way to remember what was an individual answer. Equip the group algebra over a field with

$$
\Delta e_g=e_g\otimes e_g,\qquad \epsilon(e_g)=1,\qquad S(e_g)=e_{g^{-1}}.
$$

The vectors with $\Delta x=x\otimes x$ and $\epsilon(x)=1$ are precisely the original basis. Comparing mixed coefficients forces at most one nonzero component and the counit fixes it to one. Consequently Hopf maps between these algebras recover exactly group homomorphisms. The functor is fully faithful and strong symmetric monoidal since $e_{(g,h)}$ corresponds to $e_g\otimes e_h$. Forget copying and even groups of order four can become indistinguishable. See [[Group classification and tensor equivalence]].

## What any bilinear tensor gives us

Fix $U$. Send $T:U\times V\to W$ to the family $u\mapsto T(u,-)$ of arrows from $V$ to $W$. Choosing a basis of $U$ names the arrows of a two-vertex quiver. A pair $(B,C)$ is a morphism precisely if $CT(u,v)=T'(u,Bv)$. Composition is componentwise. This is an equivalence with representations of that quiver, with inverse given by linear extension in the arrow labels. For higher tensors choose a grouping and dualize slots as needed. The choice matters.

For a product $T:V\times V\to V$, a second construction needs no basis. Put $L_u v=T(u,v)$. A word $u_1\otimes\cdots\otimes u_r$ acts by $L_{u_1}\cdots L_{u_r}$, and the empty word acts by identity. This is a representation of the free associative tensor algebra on $V$. Product-preserving linear maps intertwine the actions along the induced maps on words. The relation $L_uL_v=L_{T(u,v)}$ holds exactly when the product is associative. For a unit one also imposes $L_1=I$.

Thus associativity says precisely when nested left actions collapse to one multiplication. Even then the representation need not be faithful without a unit.

## A topological route

Take the nerve of the one-object category of $G$. In degree $r$ it has tuples $G^r$. Faces drop an end or multiply neighbors, and degeneracies insert the identity. The two ways to multiply three neighbors agree by the displayed contraction. Realization gives $BG$. Applying a homomorphism entrywise commutes with every face.

In integral homology the boundary $[g|h]\mapsto[h]-[gh]+[g]$ presents $H_1(BG;\mathbb Z)=G_{\mathrm{ab}}$. A second copy of that answer lives in the augmentation ideal $I$ of the integral group ring. The map $[g]\mapsto e_g-1$ induces an isomorphism to $I/I^2$ because the relations are exactly the products $(e_g-1)(e_h-1)$ up to sign. This gives a concrete comparison between topology and a first-order arithmetic observation.

**Next test.** Which observations descend after we forget the copying operation? Compare [[The growth spectrum of a group]] and [[Group tensors in the asymptotic spectrum]].
