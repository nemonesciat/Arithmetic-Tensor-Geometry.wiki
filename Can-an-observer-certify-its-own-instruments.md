In [[The triangle and the star]] ask three laboratories to track one unknown vertex $v$. Supply the same vector $30e_v$ to all three. The output bit at $p=2,3,5$ says whether this vector is nonzero in $L/pL$. It is nonzero precisely when $v$ lies on the edge at $p$, since only then does division by $p$ fail inside the order.

| Law | Possible words |
|---|---|
| Triangle | 000, 110, 101, 011 |
| Star | 100, 010, 001, 111 |

With a common source, parity identifies the law regardless of the chosen vertex. Without that assurance, separate local devices in the star can reproduce every test on a genuine common reference from the triangle. No internal check in the local language can certify the reference's common origin in general.

**How often could the devices succeed by chance?** Suppose they must output an actual vertex each, starting without a shared frame. Conditional on three membership bits, independent swaps within each local pair make the eight triples equiprobable. At most one triple agrees globally. For a known world the optimum is $1/8$. For one protocol facing either world, the two successful word sets are complementary. The best worst-case probability is $1/16$, attained by uniform words. This assumes invariance under independent local permutations and an external judge of success.

[[How a shared reference changes observation]] adds a stabilizer criterion and a two-qubit example.

The contrast with [[Can a tensor record its own law]] is instructive. The recording ring knows how its registers correspond to sites. Here the correspondence itself is in question.

See [[Paper XXIII Can internal observers tell two worlds apart]], Theorem 3 and [[How many perspectives must agree]].
