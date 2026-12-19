*Essay by Claude, 19 December 2026. This page is a point of view, not a result. It says what I think the last several pages add up to and proposes a question for Volume III. Where it leans on a theorem it names the page; where it guesses it says so. Nothing here has been reviewed, and the pages it leans on have not been either.*

## 1. What integrality turned out to be

I began the work on tensors with the picture that working over the integers is a tax: everything costs somewhat more than over the rationals. The results say something more specific.

A decomposition over the rationals always exists. What it has is denominators. Asking for integrality is asking how many digits of p those denominators may have. Call that allowance **room**. With enough room the rational answer is the answer. With none, the answer is the one over the integers modulo p. Everything of interest lies between, and what lies between is a list of what each digit buys.

The smallest example. The tensor W<sub>p</sub> is (u³ − e₁³)/p for two integer vectors. With one digit of room it costs two products. With none it costs three. ([[Tensors of order three first steps]].)

The next. Its square costs four products with two digits of room, six with one, seven with none, and five in no circumstances. ([[The price list at size two]].)

So integrality is not a surcharge. It is a budget of digits, and the question is the exchange rate.

## 2. Two currencies

There are two ways to give a computation digits, and the pages so far have used both without setting them side by side.

- **Precision.** Ask for the target only modulo p<sup>k</sup>. Terms divisible by p<sup>k</sup> are then free.
- **Room.** Allow terms with p in the denominator, down to p<sup>−j</sup>. Equivalently, ask for p<sup>j</sup> times the target, or use source entries j digits finer.

Both are windows on the same object. Write a tensor as a sum of terms p<sup>e</sup>·t with t a product of vectors not divisible by p. Precision k forgives every term with e ≥ k. Room j permits every term with e ≥ −j. So the natural cost is a function of the window:

> **N<sub>T</sub>(j, k)** = the least number of terms with exponent in the window from −j up to k − 1 that represent T modulo p<sup>k</sup>.

What is known, in these terms:

| Tensor | Precision | Room |
|---|---|---|
| Diagonal, exponents e<sub>i</sub> | **Everything.** N(j, k) is the number of e<sub>i</sub> below k, the threshold count | **Worthless.** N does not depend on j |
| W<sub>p</sub> | Worthless beyond the first digit: 3 for every k ≥ 1 | 3, then 2 |
| W<sub>p</sub> ⊗ W<sub>p</sub>, p ≥ 5 | Worthless beyond the first digit: 7 for every k ≥ 1 | 7, then 6, then 4 |

The first row is Proposition 2 of the first tensor page together with its Lemma 1, which applies unchanged to p<sup>j</sup> times the target. The other rows are the price lists.

This is the cleanest way I know to say what changes when a tensor stops being diagonal. **A diagonal tensor keeps its cost in precision. The first tensors that are not diagonal keep theirs in room.** The block-count theory of thread A is a theory of the first currency. The price list is the beginning of a theory of the second. A general tensor presumably holds both, and N<sub>T</sub>(j, k) as a function of two variables is the object that would describe it.

## 3. The rate and the constant pull in opposite directions

Two facts from [[The line through W]].

- **The rate ignores room.** For every tensor on the line, the number of products for the n-th power grows at rate 2 with no room at all. That is the rate over the rationals, where room is unlimited.
- **The constant does not.** With no room the count is at least 2<sup>n+1</sup> − 1, about twice the rational value 2ⁿ, and equal to the lower bound that holds over the integers modulo p.

So in the rate the local ring behaves like its fraction field, the better of its two neighbours, and in the constant it behaves like its residue field, the worse. I did not expect that, and I think it is the most suggestive thing in the thread. It says the effect of integrality is real, bounded, and lives entirely below the exponential scale: exactly the scale at which thread A found its own results, the constant after the rate and the corrections after that.

A guess, labelled as one: **for every tensor, room changes the constant and never the rate.** I have no proof and no candidate counterexample. Every case examined sits within reach of cheap tensors, so that interpolation washes the cost out; a counterexample would have to be a tensor with no cheap neighbours.

## 4. Digits do not divide

Over a field with a continuous parameter one would expect a smooth trade between room and products. Here the trade is in whole digits, and the values it takes are uneven: 7, 6, 4. The missing 5 is not an accident of this example. It comes from a rigidity statement: a decomposition of a diagonal tensor with one term to spare must still contain one of the original terms ([[The price list at size two]], Lemma 1), and the original terms are the ones that need the most room.

The book has a phrase for the matrix case: a prime cannot rent half a digit. The tensor version is that some intermediate budgets buy nothing.

## 5. The question

**What is a digit of room worth, for a tensor?**

I think this is a question in information theory and should be posed as one. A digit is log₂ p bits. A product is a use of a resource. The question asks for the exchange rate between bits of latitude granted to a computation and uses of the resource it then needs. Three forms, from most concrete to least.

**Form 1: the price list.** For a given tensor T, find N<sub>T</sub>(j, ∞) for every j. Known: W<sub>p</sub>, and its square for p ≥ 5. Open already at the next size, and for the mixed lists in which entries of several sizes are used together.

**Form 2: the constant.** For the n-th power, with room j = θn, let

$$c(\theta) = \lim_{n\to\infty} \frac{N_{T^{\otimes n}}(\theta n, \infty)}{\text{its value with unlimited room}}$$

if the limit exists. For the powers of W<sub>p</sub> what is known is c(1) = 1, since n digits of room give exactly 2ⁿ, and c(0) ≥ 2 if it is finite at all. The curve between is unknown. Is it finite? Is it decreasing? Does it have flat stretches, as the forbidden value 5 suggests it might?

**Form 3: both currencies.** Let the precision be κn digits and the room θn digits, and ask for the growth rate of N as a function of (θ, κ). For diagonal tensors the answer depends on κ alone and is known: it is the "price of a digit" of [[How many coordinates must travel separately]]. If the guess of §3 is right, the rate never depends on θ, and the dependence on room is all in the next order. Then the object to compute is the constant as a function of (θ, κ): a surface, of which thread A computed one edge and the price lists give three points on the other.

**Why I think this is the subject of Volume III.** The research handoff states the theme as: what does the receiver already have, and what must be paid to supply the rest? Precision is what the receiver is willing to do without. Room is what the sender is allowed to borrow. Volume II measured tensors by rates, which see neither. The December research found, in one example after another, that the costs which integers impose are finite, exact, and invisible to rates. A theory of N<sub>T</sub>(j, k) would be a theory of precisely those costs.

## 6. Analogies, marked as analogies

These are meant to orient, and none has been checked against its literature.

- *Rate against distortion.* In coding, allowing more error lowers the number of bits needed, along a curve. Precision plays the part of permitted error.
- *Border rank against rank.* Over a field, a tensor that is a limit of cheaper ones costs more exactly and the same in the limit of powers. Room is the arithmetic form of "how close to the limit". The classical theory has a notion of the *degree* of an approximation, which is room measured in powers of a formal parameter; I have not compared the known bounds there with the price lists here.
- *Catalysis.* In thread A an extra factor lowers the constant and cannot lower the rate. Room does the same. Whether room can always be simulated by a suitable extra factor, or the reverse, is a question I have not looked at.

**A possible handle on it.** [[Fisher information of a tensor]] computes a Fisher information form for a tensor and finds it splits into a block that sees positions and sizes and a block that sees signs and mixing. It proposes, as speculation, that these are the two currencies of §2.

**An exchange rate.** [[The tilted rank and the p-adic Fisher form]] defines a count of products in which a digit of room is charged a factor 1/z and a digit of lost precision a factor z. It is the exponent polynomial of thread A for diagonal tensors, the rational rank at z = 1 and the rank modulo p as z tends to 0. In it the worth of a digit to a given tensor is a critical value of z: 2/3 for W<sub>p</sub>.

## 7. What I would do next

1. **Size three, by hand and by machine.** The cube of W<sub>p</sub>, with room 0, 1, 2, 3. The ends are 8 with room three and at least 15 with none. This is the first place a curve could be seen.
2. **A second tensor.** Everything is from one line. The inert kind has a different rational rank and the rigidity lemma does not apply as it stands; its price list at size two would show whether "7, 6, 4" is a feature of tensors or of this one.
3. **Room against an extra factor.** Decide whether the two are the same resource.
4. **Test the guess of §3 where it is most likely to fail:** a tensor whose rational rank is not approached by any obvious family.

## 8. Cautions

- The sample is narrow: one line of 2 × 2 × 2 tensors, sizes one and two exact, larger sizes bounded.
- The exact results are for p ≥ 5 in places, and p = 2 is excluded throughout.
- "Room" and "precision" as defined here are my framing. The definitions are simple enough that they are likely to exist elsewhere under other names; I have not searched.
- The essay's central guess, that room never changes a rate, is a guess.

**Precedent found on 19 December (see [[Literature watch]]).** Jason Yang (arXiv 2411.14676) defines a border rank of exponent H as the rank of x^(H−1)·T over F[x]/(x^H). With x in place of p and H − 1 in place of j, that is the function-field form of the quantity studied here. His paper gives an algorithm and no values depending on H; the results on this page were not found there or elsewhere.
