Let $A_w=k1\oplus ke\oplus W$ where $W$ has dimension $h$ over the field of size $q$. The one hidden product is $e^2=w\ne0$. All other products of radical basis vectors vanish.

A query names one matrix of size at most $m$. Its entries involve at most $m^2$ directions in $W$. For any two hidden vectors outside their span, an automorphism of $W$ fixing the span takes the first vector to the second. This identifies the algebras while fixing the question, so the answers coincide.

Always answer as for the outside candidates. Each question eliminates at most $q^{m^2}-1$ possible nonzero vectors along this branch. Deterministic exact recovery in named coordinates needs at least

$$
\left\lceil\frac{q^h-2}{q^{m^2}-1}\right\rceil
$$

queries in the worst case when $h>m^2$. This remains true for adaptive questioning. All these laws are isomorphic, so the bound does not apply to recovery up to isomorphism. That distinction is central to [[Paper XXV Can consistency costs recover multiplication]].
