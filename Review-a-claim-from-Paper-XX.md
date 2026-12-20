# Review a claim from Paper XX

**Does this lemma about roots of unity have a known reference?** A citation, a counterexample or an objection to one step would help. No background in this project is needed.

Let A and B be finite sets of complex roots of unity, each containing 1 and containing all conjugates over the rationals of each of its elements. Assume that all products ab, one element from each set, are distinct. Let r and s be the least common multiples of the orders in A and B respectively.

**Claim.** The joint period lcm(r,s) factors as a product of coprime integers u and v with u at least |A| and v at least |B|.

1. The sets of quotients A/A and B/B meet only at 1. Any other common quotient gives two different representations of one product.
2. For any odd prime p dividing r, choose an order h in A divisible by p. All primitive h-th roots occur in A. Choose an integer k so that both k and k+h/p are coprime to h. At p avoid at most two residues, and at every other prime dividing h avoid zero. The Chinese remainder theorem gives k. Thus A/A contains exp(2πi/p). Hence r and s share no odd prime.
3. If four divides r, a primitive root of order divisible by four occurs with its negative. The quotient −1 cannot occur on both sides, so gcd(r,s) is at most two.
4. If the periods are coprime take u=r and v=s. Otherwise one set, say A, has no antipodal pair. Its period is twice an odd integer. Squaring is injective on A into the roots of order dividing r/2. Therefore u=r/2 and v=s work, with the roles exchanged if needed.

**Particularly useful feedback** would be a reference for step 4 combined with step 2 in the case where the products occupy only part of the cyclic group. Does a known result on cyclic factorizations give this directly?

The application is to rational orthogonal measurement schedules in odd dimensions. [Paper XX, Theorem 8, pp. 9–10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xx-observation.pdf) · [[Sources on projected observations]] · [Leave a comment as a GitHub issue](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/new)

This is an AI-assisted research draft. The lemma has a written argument and finite checks. The Lean file covers supporting steps only. Independent verification and priority review are pending.
