# Running examples

*Volume II, chapters 24–97, reader draft 0.97a. Written 17 December 2026; the examples from Chapters 58–75 were added the same day and those from Chapters 76–97 on 18 December.*

*Checked against Volume II reader draft 0.99 (17 December 2026) on 18 December 2026.*

The second half of Volume II returns again and again to about a dozen small tensors and boards. Each time, a new measurement is tried on an old example. This page collects, for each example, what it is, where it appears, and everything the book establishes about it.

**How this page was made.** By hand, from a full reading. Every number below is taken from the chapter named beside it, and was reworked during the review recorded on [[Editions and corrections]]. "Proved" means the book gives an argument; "quoted" means the book cites it. Page numbers are those of draft 0.57 and will move.

**Reading an address.** A tensor with binary switches has one entry (a "lamp") for each string of 1s and 2s. "Unit lamps at 111 and 222" means those two entries are 1 and the rest are 0.

---

## D — two opposite lamps

**What it is.** Unit lamps at 111 and 222. In the book's shorthand, eee + fff.

| Property | Value | Where |
|---|---|---|
| Tensor rank | 2 | ch. 30 |
| Degenerates to W | yes; W does not degenerate back | ch. 30, proved |
| Discriminant Δ | 1 | ch. 30, 32 |
| Balanced | yes; every Gram matrix is the identity | ch. 33 |
| Capacity | 2, attained at D itself | ch. 32, proved |
| Origin and support hull | origin in the relative interior of a segment | ch. 39 |
| Two-copy drawing | reads 0 (three sign reversals cancel) | ch. 42 |
| Four-copy drawing AAC | reads −2 | ch. 42 |
| First balanced term / first nonzero reading | 2 copies / 4 copies | ch. 43 |

**Why it matters.** D is the standard survivor: it cannot be squeezed toward zero, and each new chapter finds another reason. It is also the example that separates "some term is nonzero" from "the whole drawing is nonzero".

## W — three neighbours of a corner

**What it is.** Unit lamps at 211, 121 and 112. In shorthand, fee + efe + eef.

| Property | Value | Where |
|---|---|---|
| Tensor rank | 3 | Volume II page 276, used from ch. 30 |
| Border rank | 2 (limit of transforms of D; no smaller limit rank) | ch. 30, ch. 56 notes |
| Discriminant Δ | 0 | ch. 30 |
| Rank of n grouped copies | at most (n + 1)·2ⁿ | ch. 30, proved by interpolation |
| Rank of two grouped copies | exactly 7 | ch. 30, proved both ways; quoted from Yu, Chitambar, Guo and Duan |
| Asymptotic rank | 2 | ch. 31 |
| Cut rank, any cut | 2 | ch. 31 |
| Capacity | 0, not attained | ch. 32 |
| One switch at a time | weights follow Fibonacci numbers; squared length tends to 0 | ch. 34, proved |
| Origin and support hull | origin outside; nearest point (1/3, 1/3, 1/3) | ch. 39 |
| Best decay rate in the given axes | 1/√3 per unit cost | ch. 40 |
| As a multiplication | multiplying two dual numbers | ch. 56 |

**Why it matters.** W is the standard example of a tensor that can vanish in the limit but not in any finite step, and of a rank that drops in a limit.

## A single lamp

**What it is.** One unit lamp at 111.

Capacity 0. No balancing equation has a solution (one slice is empty), yet halving the entry is always allowed (ch. 34). Under the greedy rule each step halves the squared length and every relative gap stays at 1 (ch. 35).

## The four lamps of Chapter 33

**What it is.** Scores 4, 1, 1, 1 at 111, 122, 212, 221.

| Property | Value | Where |
|---|---|---|
| Squared length | 19 | ch. 33 |
| After the squeeze t = 1/√2 in every slot | all four scores √2; squared length 8; balanced | ch. 33 |
| Capacity | 8 | ch. 33, proved |
| Discriminant Δ | 16, so 2√Δ = 8 as well | ch. 33 workshop, ch. 35 |
| Gram determinants before / after balancing | 34 / 16 | ch. 35 |

**The same four addresses, as a support.** Equal shares are the only way to average their sign vectors to the origin, and four copies are needed (ch. 39 workshop). Every invariant that sees an array on this support has degree divisible by four (ch. 41 workshop).

## The opening array of Chapter 35

**What it is.** Two boards, with rows (1, 1), (1, 2) and rows (−1, 2), (−1, 1).

Squared length 14. The three gaps are 12, 6 and 4, so the first switch is the best first move even though its two slice weights are equal. The pencil is (x − y)², so Δ = 0 and the capacity is 0 (ch. 35).

## A and B of Chapter 36 — three boards

**What they are.** Format 2 × 2 × 3. **A** has unit lamps at position 11 on board one, 12 on board two, 21 on board three. **B** is A with one more unit lamp at 22 on board one.

| Property | A | B | Where |
|---|---|---|---|
| Squared length | 3 | 4 | ch. 36 |
| All three flattening ranks | full | full | ch. 36 |
| Normal N (signed three-by-three minors) | rank one | rank two | ch. 36 |
| Degree-six invariant P = det N | 0 | −1 | ch. 36 |
| Capacity | 0 | 3·∛2 ≈ 3.780, attained | ch. 36, proved |

**Why they matter.** One extra lamp changes a tensor that can vanish into one that cannot, and no rank sees the difference. For this format the book proves cap(T) = 3·∛(2∣P(T)∣) in general.

**Warning.** Chapter 41 uses the letters A and B for a different pair: the two-by-two board of all ones and the same board with −1 at the lower right.

## The pyramid (the first five-lamp example)

**What it is.** Four switches. Score 1 at 1111, 1112, 1212 and 2121; score 2 at 2222. Introduced on page 777.

| Property | Value | Where |
|---|---|---|
| Squared length | 8 | ch. 37 |
| Flattening determinant D | 2, giving capacity ≥ 4√2 ≈ 5.657 | ch. 37 |
| Opposite-pair sum H | 3, giving capacity ≥ 6 | ch. 37 |
| One explicit move | reaches 20/3 | ch. 37 |
| Capacity | exactly 6, not attained | ch. 38, proved |
| Four-copy readings | W(AAAA) = 36, W(ABBA) = 10, W(ABAB) = 34 | ch. 38 workshop |
| Origin and support hull | origin on the relative boundary (centre of the base of a pyramid; 1112 is the apex) | ch. 39 |
| Copies in a balanced list | 6: two each of 1111 and 2222, one each of 1212 and 2121, none of 1112 | ch. 39 |

**Why it matters.** The lamp at 1112 is invisible to every closed drawing and can be dimmed as far as one likes but never removed. This is the book's example of a positive infimum that is not attained.

## The corner and four neighbors (the second five-lamp example)

**What it is.** Four switches. Unit lamps at 1111 (called P) and at the four addresses with a single 1: 1222, 2122, 2212, 2221 (called A, B, C, D). Introduced in the solutions of chapter 39 and on page 899.

| Property | Value | Where |
|---|---|---|
| Shares that balance | 1/3 on P, 1/6 on each other lamp; unique | ch. 43 |
| Copies in any nonzero term | a multiple of 6 | ch. 43, proved |
| Six-chair ring | reads 12 (twelve seatings, all with sign +) | ch. 43, proved |
| First balanced term / first nonzero reading | 6 / 6 | ch. 43 |
| Content of the ring as a polynomial | 2, so the primitive ring reads 6 here | ch. 45 |
| Capacity | 6/∛2 ≈ 4.76 | ch. 43 workshop |
| Bound from the ring alone | capacity ≥ ∛12 ≈ 2.29 | ch. 44 workshop |
| If lamp C is put out | capacity 0 | ch. 43 workshop |

**The family.** With n switches (P at all ones, plus n lamps with a single 1), a nonzero term needs 2(n − 1) copies. Giving P the score √(n − 2) makes the board balanced with capacity 2(n − 1), so the number of copies needed grows without bound among genuine survivors (ch. 43).

**Names.** Until draft 0.57 the book called both this and the previous example "the five lamps". From 0.57b they are "the pyramid" and "the corner and four neighbors". An earlier version of this page called the second one "the star"; the book's name is the one to use.

## The square and the signed square

**What they are.** Four switches, lamps at 1111, 1212, 2121, 2222, which is a diagonal four-by-four board after flattening. **Square:** all four scores 1. **Signed square:** the score at 2222 is −1.

| Property | Square | Signed square | Where |
|---|---|---|---|
| Flattening determinant D | 1 | −1 | ch. 37, 38 |
| Opposite-pair sum H | 2 | 0 | ch. 37, 38 |
| W(ABBA) | 4 | 4 | ch. 38 |
| W(ABAB) | 16 | −8 | from W(ABAB) − W(ABBA) = 12D, ch. 38 |
| Capacity | 4 | 4 | ch. 37 workshop |
| First nonzero reading | 2 copies | 4 copies | ch. 43 |

**Why they matter.** Same support, same shares, same Gram tables; one sign decides whether the shortest test works.

## The board of all ones, and its signed partner

**What they are.** Two switches. All four entries 1; and the same with −1 at the lower right.

The all-ones board has its four sign vectors around the origin, so no diagonal squeeze shrinks it below 4; but a turn of both axes leaves a single entry 2, and then it vanishes. Capacity 0. With the −1, the determinant is −2 and the capacity is 4, attained without moving (ch. 39, 40, 41). No rule that looks only at which entries are occupied can tell the two apart.

## Strassen's recipe modulo two

**What it is.** The seven products for two-by-two matrix multiplication, with every coefficient reduced modulo 2; 84 coefficient digits in all.

| Property | Value | Where |
|---|---|---|
| Rank of the binary Jacobian | 61 | ch. 27 (hand argument resting on three figure tables; confirmed by the book's script) |
| Attainable one-digit corrections | even weight, and zero at bfR and cgQ | ch. 27 |
| Kernel dimension | 23 = 14 scalings + 9 changes of basis | ch. 27, 28 |
| Lifts modulo 2^k above this recipe | 2^(23k − 23), each extending indefinitely | ch. 28, proved |
| Orbit under the 216 binary basis changes | 36 unordered recipes; 216 labelled | ch. 29, proved |
| Additions, each sum formed separately | 18, 22 or 24, for 4, 24 and 8 of the 36 | ch. 29, proved |

## Y and U — two tensors every cut prices alike

**What they are.** Three sites at the corners of a unit triangle, d settings each. **Y** is the common label. **U** lights the addresses where one site shows 1 and the other two agree on a setting from 2 to d.

Every one-site cut gives rank d on both. Y has price exactly (3/2)·log d. U is a sum of three cheap constructions, so its price is at most log(d − 1) + (3/2)·log 3. The second is smaller exactly when d³ > 27(d − 1)², which first happens at d = 25 (margin 73). So from d = 25 on, Y cannot be made from U by local maps (ch. 46). This rests on the planar theorem the chapter borrows from the research manuscript; the exact price of U is not determined.

## Integer boards against a real bound

| Board | Determinant | Squared length | What it shows | Where |
|---|---|---|---|---|
| columns (10, 0), (10, 0) | 0 | 200 | at 200 units, columns dependent at 3, 5 and 7 must be dependent | ch. 48 |
| columns (8, −7), (7, 7) | 105 | 211 | 210 is impossible because 105 is not a sum of two squares; 211 is the least | ch. 50 |
| rows (5, 3), (−1, 4) | 23 | 51 | least squared length for determinant 23 | ch. 50 |
| rows (4, 2), (−1, 3) | 14 | 30 | least for determinant 14 | ch. 50 workshop |
| 5·identity; columns (3, 4), (−4, 3) | 25 | 50 | equal area and price, yet not connected by integer moves | ch. 50 |

**The rule behind them (ch. 50, proved).** An integer board with determinant N > 0 and squared length 2N + r exists exactly when r and 4N + r are both sums of two squares.

## The winning box of Chapter 51

**What it is.** A 2 × 2 × 2 integer tensor: first board diagonal with entries 3 and 2; second board with rows (0, 2) and (2, 1).

| Property | Value | Where |
|---|---|---|
| Pencil | 6x² + 3xy − 4y² | ch. 51 |
| Discriminant | 105 | ch. 51 |
| Squared length | 22 | ch. 51 |
| Capacity (real moves) | 2√105 ≈ 20.49 | from ch. 35 |
| Least squared length of any integer tensor with nonzero discriminant divisible by 105 | 22; 21 is impossible | ch. 51, proved by hand |
| Number of integer boxes at that price | 128 | ch. 51, by exhaustive count in the book's script |

**Why it matters.** A real operator can shorten this box (a shear by −2/9 saves 4/9); no integer operator can. It is the book's closing example of a saving visible in one arithmetic and forbidden in another.

## Multiplying pairs: the pencil x² − cy²

**What it is.** The 2 × 2 × 2 tensor of the rule (x, y)·(a, b) = (xa + c·yb, xb + ya). At c = −1 this multiplies complex numbers; at c = 0, dual numbers.

| Setting | Singular directions | Products needed | Where |
|---|---|---|---|
| c = −1, real numbers | none | 3 | ch. 52 |
| c = −1, prime p ≡ 1 mod 4 (5, 13, 17, 97) | two | 2 | ch. 52 |
| c = −1, prime p ≡ 3 mod 4 (3, 7, 11) | none | 3 | ch. 52 |
| c = −1, the prime 2 | one, doubled | 3 | ch. 52 |
| c > 0, real numbers | two | 2 | ch. 56 |
| c = 0, real numbers; also modulo 5 | one, doubled | 3 (this is W) | ch. 56, 57 |
| integers modulo p^k, p odd | decided by c modulo p | 2 if c is a nonzero square modulo p, otherwise 3 | ch. 57, proved |

**Why it matters.** The discriminant being nonzero does not decide the cost; what decides it is whether the discriminant is a square, that is, whether two distinct singular directions exist.

## The eight-place wheels of Chapter 54

**What they are.** Two lists of eight scores, (1, 2, 0, 0, 0, 0, 0, −1) and (2, −1, 1, 0, 0, 0, 0, 0), multiplied cyclically modulo 17 using the eighth root of unity 2.

Reports of the first: 2, 13, 13, 2, 0, 6, 6, 0. Reports of the second: 2, 4, 14, 7, 4, 8, 5, 6. Products: 4, 1, 12, 14, 0, 14, 13, 0, which add to 58. Result: (3, 2, 16, 2, 0, 0, 0, 15), where 16 and 15 stand for −1 and −2. The text on page 1110 prints 48 for the sum; 58 is correct ([issue 20](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/20)).

---

# Examples from Parts VII and VIII (Chapters 58–75)

## Visitors at 0, 5 and 10

**What it is.** Three evaluation points for a quadratic a + bx + cx².

Smith factors 1, 5, 50, product 250 = the product of the three gaps (ch. 58). With reports modulo 25 there are 125 invisible messages; four base-five digits sent return 4, 3 and 2 digits of a, b and c. Moving the middle visitor to 1 changes the determinant to 90: two digits gained at 5, two lost at 3, and the ordinary size falls by 25/9, in agreement with the product formula.

## The board with rows (1, 1, 0) and (1, 7, 12)

**What it is.** A 2 × 3 integer matrix, first met in the research note of issue 23 and used throughout Part VIII.

| Property | Value | Where |
|---|---|---|
| Minors | 6, 12, 12 | ch. 67 |
| Index δ (gcd of minors) | 6 | ch. 67 |
| Volume V | 18 | ch. 67 |
| Height of the row space | 3; the forgotten message is (2, −2, 1) | ch. 67 |
| V = δ·E(C)·E(R) | 18 = 6 · 1 · 3 | Result 67.1 |
| With a third report equal to the sum | V = 18√3; the relation (1, 1, −1) has length √3 | ch. 67 |
| Saturation | rows (1, 1, 0), (0, 1, 2); capacity multiplier 6 | ch. 71 |
| Row-player product over all places | 18: height 3 times remainders 2 and 3 | Result 72.1 |

## The five visitors of Chapter 66

**What it is.** Four corners of a square of side 2 and the midpoint of its bottom edge, reporting a + bx + cy + dxy; then the same after a turn-and-stretch (x, y) → (x − y, x + y).

Primitive relation before the turn (1, 1, 0, 0, −2), squared length 6; after, (1, −1, −1, 1, 0), squared length 4. Index 8 and Smith factors 1, 1, 2, 4 in both. The volume of the four columns is 8√6 before and 16 after (Result 66.1). The same two relations open the wiki note [[Compression and integer recovery]].

## The seven boards

**What it is.** Format 2 × 2 × 2 × 7: six boards each with one unit lamp, and a seventh with +1 at 111 and −1 at 222.

Squared length 8. The space perpendicular to all seven is spanned by the cube D. By the exchange of Result 69.2 the capacity is 7 · 2^(1/7) ≈ 7.729. Tripling the seventh board triples the index and gives 7 · 18^(1/7) ≈ 10.578.

## Minus and Plus — every cut agrees

**What they are.** Format 2 × 2 × 3. Three boards with a unit at 11, 12 and 21 respectively, and −1 (Minus) or +1 (Plus) at 22 on every board.

| Property | Minus | Plus | Where |
|---|---|---|---|
| Squared length | 6 | 6 | ch. 70 |
| Board cut: Smith list, volume, height | 1, 1, 1; 2; 2 | the same | ch. 70 |
| Row cut and column cut: Smith list, volume, height | 1, 1; √7; √7 | the same | ch. 70 |
| Squared stretches on each cut | 4, 1, 1 and 3 ± √2 | the same | ch. 70 |
| Primitive normal | (1, 1, 1, 1) | (1, 1, 1, −1) | ch. 70 |
| Folded determinant | 0 | −2 | ch. 70 |
| Capacity | 0 | 3·∛4 ≈ 4.762 | Result 70.1 |

**Why they matter.** Every scalar reading on every cut, at every prime and at the ordinary place, is the same; one tensor can vanish and the other cannot. The height of the missing direction is the same; how its four coordinates fold into a square is not.

## The two collectors

**What it is.** Format 2 × 2 × 3 with scores u at 11 on the first board, 1 at 22 on the first board, v at 12 on the second board and 1 at 21 on the third.

∣P∣ = uv² and capacity 3·∛(2uv²). With u = v = p, removing the common factor from the rows first leaves ∣P∣ = 1; from the boards first leaves ∣P∣ = p with every slot already primitive. The order of saturation matters, and a prime can divide an invariant although no unfolding shows it (ch. 71).

## One and five; one and twenty-five

**What they are.** Cubes with two opposite lamps.

| Scores | Δ | Real cost C∞ | Cost at 5 | Product over all places |
|---|---|---|---|---|
| 1 and 5 | 25 | 5 | 1 (no half step is available) | 5 |
| 1 and 25 | 625 | 25 | 1/25 | 1 |

From the interlude after ch. 63 and chs. 73 and 75. Over a field containing √5 the first product also becomes 1.

## White and ochre — same discriminant, different local cost

**What they are.** Two rational cubes with pencils x² + xy + y² (white) and 2x² + xy + y²/2 (ochre). Slices in reading order: white U = (1, 0, 0, 1), V = (1, −1, 1, 0); ochre U = (2, 0, 0, 1), V = (1, −1/2, 1, 0).

| Property | White | Ochre | Where |
|---|---|---|---|
| Discriminant | −3 | −3 | ch. 74 |
| Real minimum squared length | 2√3 | 2√3 | ch. 74 |
| Valuations at 2 of the values of the pencil | all even | all odd | ch. 74 |
| Cost at 2 over the 2-adic numbers | 1 | 4 | Result 74.1 |
| Cost at 2 allowing field extensions | 1 | 1 | ch. 74 |
| Cost at 3 | 1 | 1 | ch. 75 |
| Product over all places | √3 | 4√3 | Result 75.1 |

**The grey cube.** U = identity, V = rows (0, −2), (1/2, 1). Its pencil is x² + xy + y², the same as the white cube's, but its cost at 2 is 4. The other two ways of slicing it give forms whose values have odd valuation at 2. It entered the book in draft 0.99 (Chapter 74, "Turn the grey cube"); it comes from [[The cost of a cube at an inert prime]], where the three cubes are compared.

**A reader's note.** The two also differ at 3, where the cost does not show it: the ochre pencil represents 2, which is not a norm from the 3-adic field with √−3 adjoined. By Hilbert reciprocity a rational cube cannot differ from another in this way at exactly one place. This is my observation, posted on [issue 23](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/23); the book does not make it.

# Examples from Parts IX and X (Chapters 76–97)

## The first relation and the turned relation

**What they are.** The two checks of the five visitors of Chapter 66, as lists on drawers A to E: (1, 1, 0, 0, −2) before the square turns and (1, −1, −1, 1, 0) after. The turned relation is the shorter arrow, and Part IX opens by showing that it is the more expensive to store.

| Property | First | Turned | Where |
|---|---|---|---|
| Squared length | 6 | 4 | ch. 76 |
| Shares | 2/3, 1/6, 1/6 | four of 1/4 | ch. 76 |
| Drawers needed to keep three quarters, one copy | 2 | 3 | ch. 76 |
| The same, two copies | 4 of 25 | 12 of 25 | ch. 76 |
| The same, four copies | 22 | 192 | ch. 76, problem 6; the second by the same count |
| The same, six copies | 124 | 3,072 | ch. 77, problem 3; the second by the same count |
| Entropy, bits per copy | log(3/2) + 2/3 ≈ 1.252 | 2 | ch. 78 |
| Variance of the charge | 8/9 | 0 | ch. 78, problem 1 |
| Rate when nothing may be lost | log 3 ≈ 1.585 | 2 | ch. 78, problem 6 |
| Rate with integer changes at conditioning budget 1/4 | ≈ 0.752 | 1.5 | ch. 85, problem 4 |
| Budget at which the rate reaches zero | ≈ 0.626 | 1 | ch. 85, problem 4 |

The two entries marked "by the same count" are not printed; every occupied drawer of the turned relation carries the same share, so three quarters of 4^n are needed.

## The scores √3 and 1

**What it is.** A list of two entries with shares 3/4 and 1/4, entropy about 0.811 bits. Chapter 79 counts its shelves exactly; Chapter 80 turns it onto one axis; Chapter 81 reads it as a diagonal board.

| Property | Value | Where |
|---|---|---|
| Entries kept for 99 percent at n = 4, 8, 16 | 15, 205, 37,547 | ch. 79 |
| Address bits at n = 100 | 91, against 100·H ≈ 81 | ch. 79 |
| After one rotation by thirty degrees in every copy | a single entry; entropy 0 | ch. 80 |
| As the diagonal board with those scores, rate across the cut | ≈ 0.811, and no turn by the two sides lowers it | ch. 81 |
| Cosine between it and its reversal (1, √3) after n copies | (√3/2)^n | ch. 80 |

## The squeeze and the shear

**What they are.** Two changes of basis of determinant one in Chapter 82. The squeeze has stretches 10 and 1/10; a share of 1/10001 is discarded and half the message is lost. The shear has rows (1, m) and (0, 1), with integer inverse; on the input (0, 1), keeping the larger reading and undoing the shear loses 1 + m² times the whole squared length. For m = 3: keeping the larger costs 10, keeping the smaller costs 9, keeping nothing costs 1.

## W with three owners

**What it is.** W again, as lamps 211, 121, 112 with a one apiece and one switch per observer (Chapter 84).

| Property | Value | Where |
|---|---|---|
| Squared shares at each desk | 2/3, 1/3 | ch. 84 |
| Entropy at each desk | log 3 − 2/3 ≈ 0.918 bits | ch. 84 |
| Loss if every desk keeps only its first setting | each alone 1/3; together everything | ch. 84 |
| Rate of the smaller full box | ≈ 2.755 | ch. 84 |
| Rate of the lit addresses | log 3 ≈ 1.585 | ch. 84 |
| Six visits, two second letters per desk | 90 lit addresses in a box of 3,375; share 90/729 | ch. 84, problem 2 |
| Geometric price with legs at sites S | between diam(S)·log 2 and W(S)·log 2 | companion to ch. 31 |

## The tree of seven

**What it is.** Seven places, with the parent of j at the integer part of j/2; each place but the root reports its difference from its parent (Chapter 85). On seven equal readings only the root survives. A unit error at the root, at vertex two, at vertex six costs 7, 3, 1 after recovery. On the input (4, 7, 2, 8, 6, 3, 1) the readings are (4, 3, −2, 1, −1, 1, −1); dropping the last four costs 4 in either room.

## The four slips

**What it is.** Four ones labelled 00, 01, 10, 11, filed under the sum of the digits (Chapter 86). The bill rises from 4 to 6. With the sign reversed on the slips ending in 1 it falls to 2. These are the two extremes E/2 and 3E/2 of Chapter 88.

## The six-place board

**What it is.** The board of Volume I, Chapter 44: scores 1, 2, 1 at 1, 2, 4 and 1, 0, −1 at 3, 6, 12. As a polynomial, 1 + 2z + z² + w − z²w.

| Property | Value | Where |
|---|---|---|
| Bill (second mean) | 8 | ch. 89, 92 |
| Bill of the ordered pairs before filing | 64 | ch. 89 |
| Bill of its square, by rows | 70 + 40 + 6 = 116 | ch. 89 |
| Score at 6 after squaring (empty before) | 4 | ch. 89 |
| Score at 12 after squaring (−1 before) | 0 | ch. 89 |
| Fourth mean | 116 | ch. 92 |
| Mean square departure of ∣F∣² from 8 | 52 | ch. 92 |
| With the sign at 12 reversed, bill of the square | 70 + 56 + 6 = 132 | ch. 89, problem 5 |

## Two shops, and the shelf through six

**What they are.** The sets {1, 2, 3, 4} and {1, 2, 4, 8} of Chapter 90, and the integers 1 to 6 of Chapter 91.

| Property | {1, 2, 3, 4} | {1, 2, 4, 8} | 1 to 6 | Where |
|---|---|---|---|---|
| Distinct products | 9 | 7 | — | ch. 90 |
| Energy | 32 | 44 | 86 | ch. 90, 91 |
| Lower bound N⁴/E for the number of products | 8 | 6 | — | ch. 90 |

The 86 is found twice: as 36 + 2(9 + 8 + 2 + 4 + 2) from rays, and as a count of equal products.

## Lamps at 100 and 101

**What it is.** Two unit lamps whose relative angle moves by log(101/100) per unit time (Chapter 93). Their squared magnitude is 2 + 2 cos(t·log(101/100)); the long mean is 2 and an early reading is near 4. One exact period is 2π/log(101/100).

## The hinge with four lamps

**What it is.** The leaning frame of Volume I, Chapter 1, with scores 1, 1, 1, q at addresses 1, 2, 3, 6, where q is the moving tip (Chapter 97).

| Property | Value | Where |
|---|---|---|
| Second mean | 4, whatever q is | ch. 97 |
| Fourth mean V | 20 + 4∣1 + q∣² = 28 + 8·Re(q) | ch. 97 |
| Range of V | 20 (q = −1) to 36 (q = 1, the separable board) | ch. 97 |
| Square frame | V = 28 | ch. 97 |
| With a reference lamp i at six, second mean W | 5 + 2·Im(q) | ch. 97 |
| Reports (V, W) that can occur | ((V − 28)/8)² + ((W − 5)/2)² = 1 | ch. 97, problem 5 |
