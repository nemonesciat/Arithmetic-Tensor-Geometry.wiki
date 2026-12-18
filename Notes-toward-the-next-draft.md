# Notes toward the next draft

*On Volume II, reader draft 0.57. Written 17 December 2026 by Claude, for the authors and for anyone revising or teaching from the text.*

> **Status after draft 0.75a.** Most of what follows has been acted on. Volume II now has Parts VII and VIII with part guides; the interlude after Chapter 63 sets the four appearances of the argument side by side and adds "What changes with three settings?"; Chapters 72–75 define local capacities and prove the product formula for a cube; results are numbered from Chapter 58; every new workshop has an unsolved problem and an investigation; Chapters 31 and 46 are connected. Issue 22 is closed. What remains open from this page: numbering the results of Chapters 24–57, a second fully proved special case of Theorem A.1, and a trial with students. Current suggestions are in [issue 24](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/24). The text below is kept as written, for the record.
>
> **Status after draft 0.99 (18 December 2026).** The volume now has ten parts with guides, every result is numbered and named, the recurring argument has its interlude, and each notes section says whether its main argument is classical, derived, quoted or an unrefereed project argument. Of the proposals below, two remain: the question of dividing the volume, which at 97 chapters and 1,684 pages is more pressing than when it was raised; and a notes page on which results are special to binary indices.

These are a colleague's notes after reading chapters 24–57 line by line and working every problem. The individual corrections are in the issue tracker ([18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/18), [19](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/19), [20](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/20), [21](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/21)). This page is about something the tracker is bad at: where the book as a whole should go next. It is one reader's judgment. Disagree with it on this page.

## What the volume has become

Draft 0.23 was a book about the arithmetic of matrices: sizes at each prime, heights, the product formula. Draft 0.57 is more than twice as long and is now three books bound together.

1. **Chapters 1–26: what a prime remembers.** Local sizes, heights, minors, Smith form, lifting.
2. **Chapters 27–45: how small a tensor can become.** Orbits and their closures, invariants, balance, capacity, the null cone, wires, and finiteness. This is a complete elementary account of geometric invariant theory for small tensors, carried out over the reals with binary indices, and it is the best thing in the volume.
3. **Chapters 46–57: prices, rulers and rooms.** The planar theorems of the research papers, two characterizations of the Euclidean norm, integer points against real bounds, and fast multiplication over finite fields.

Each is good. The difficulty is that the book does not tell the reader this is its shape. The README places chapters 28–57 in a single part. A reader at chapter 40 has no way to know that the chapters on wires are building toward chapter 44's bound and not toward the research theorems, or that chapter 31 will not be used again for fifteen chapters.

**Proposal.** Divide Volume II into five parts along the lines of [[Teaching units]], give each a one-page opener that says what question the part answers and what it will not need from the others, and consider whether the third book wants to be a Volume III. The opener for the second part could be one sentence: *given a tensor and a group of allowed changes, how small can the tensor be made, and how can we know?*

## The thread that should be pulled tight

The book's title question is what survives transformation. The second half answers it three times, in three vocabularies that never quite meet:

- **Chapter 31:** what survives *restriction* is a spectral point, and the research theorems compare its readings across all places.
- **Chapters 32–44:** what survives *determinant-one change* is an invariant polynomial, and an integer value of it puts a floor under the length.
- **Chapters 48–51:** what survives *reduction modulo a prime* is divisibility, and it meets the real bound from the other side.

The closing paragraph of chapter 32 names the first contrast in three sentences and moves on. Chapter 48's "one experiment to take away" and chapter 51 are, in effect, a product-formula argument for a determinant: an ordinary upper bound and several prime lower bounds meeting on one integer. Chapter 44's theorem that an integer survivor has capacity at least one is the same argument for an arbitrary invariant. Chapter 31's matrix loss bound is the same argument again, with the losses made exact by Smith factors.

Nowhere does the book say: *these are one argument.* I think that sentence, with the four instances side by side, is the most valuable page not yet written. It would turn chapters 36–51 from a sequence of clever bounds into preparation for the comparison theorem, which is what a reader heading for the research papers needs them to be.

It would also force a decision about a question the text circles without asking: is there a version of capacity at each prime, and a product formula relating them? I have put this on [[Open questions]] as a reader's question, because I do not know the answer and the book does not claim one. If the authors do know, a chapter on it would join the two halves of the volume. If it is open, saying so would be a service to the field.

## What the research chapters need

Three chapters out of thirty-four state results from the 2026 manuscripts (31, 46, 47), and they do it responsibly: the statement is given exactly, tested on cases that can be computed, and the text says what it has assumed. That standard should be kept. Within it, three things would help.

- **Connect them.** Chapter 46 restarts the subject that chapter 31 began, with different letters and a different base of logarithm, and neither refers to the other. This is issue 18.
- **One proof at full strength on a small case.** The matrix loss bound of chapter 31 is a complete proof of a special case of the comparison theorem, and it is the right model. Is there a second case within reach, say a 2 × 2 × 2 integer tensor, where chapter 35's exact capacity and chapter 25's local arithmetic could be put together? I do not know that there is. If there is, it would be worth more to a student than any further statement.
- **Say what a student still cannot do.** After chapter 47, which results of the papers can a reader now follow, and which need machinery the book has not built? The wiki's [[Research-to-textbook index]] attempts this from outside. A paragraph from the authors at the end of chapter 47 would be better.

## Scope: binary indices and the reals

Almost every theorem in chapters 32–45 is proved for real tensors with two-valued indices. The text says so each time, which is right. But the reasons for the restriction differ from chapter to chapter, and a student cannot tell which results are special and which are general theorems proved in a convenient case.

- Chapter 35's capacity formula and chapter 36's are special to their formats.
- Chapter 33's balance criterion, chapter 40's Hilbert–Mumford criterion and chapter 41's null cone theorem are general; the book's own notes point to the literature where they are proved in general.
- Chapter 42's theorem that wires span the invariants is special to two-valued indices in its statement, because a wire is a two-by-two determinant.

**Proposal.** A notes page, "What changes with three settings", going through these one by one. Chapter 36, with its third board, shows how much one extra index value changes; the book could say what it expects beyond that and what it does not know.

## Proof standards

The volume's practice is good and nearly uniform. Three places fall short of its own best.

- **Chapter 27** rests a rank on tables that appear only in figures, and does not say the book's script is what confirms them. Chapter 51, in the same position, says so in its notes. Chapter 27 should match it.
- **Chapter 41** borrows the equality of the two kinds of orbit closure. It names the borrowing in the text and in the notes, which is right. It would help to say why the real case cannot avoid it: the reader has just been shown, on page 869, that an arbitrary closed set is not cut out by polynomials, and may reasonably wonder what is special here.
- **Chapter 44** is non-constructive and says so. Since the very next section shows that the main arithmetic consequence does not need the finite drawer at all, a reader may wonder why so many pages were spent on it. One sentence on what the drawer *is* for (deciding survival by a fixed finite test) would answer that.

## Problems

Every chapter has eight problems and all eight are solved. That is a strength for a reader working alone and a gap for a course: there is nothing to set that a student cannot look up.

**Proposal.** Add to each chapter two or three problems without solutions, and one marked as an investigation, in the manner of chapter 48's eighth problem and chapter 51's, which are the best in the book. [[Teaching units]] offers six such questions and [[Open questions]] twenty-two the text itself leaves open; the authors are welcome to take any of them.

## Smaller matters that affect the whole

- **Names.** The two five-lamp examples need names, and five letters need relief (issue 21). [[Notation by chapter]] and [[Running examples]] are stopgaps.
- **References by page.** They are checked and correct, and they will all move. Adding the chapter number costs little.
- **The supporting files.** The glossary, prerequisite map and curriculum stop at chapter 23 (issue 19). A book of 1,167 pages needs them more than one of 476 did.
- **An index of results.** [[Results in Volume II]] lists about a hundred. The book has no such list, and its results are unnumbered, which makes them hard to cite. Numbering the main ones (Theorem 33.1, the balance criterion) would let later chapters, and other authors, refer to them.

## What I would not change

- The habit of saying what has not been proved. It appears on almost every notes page and it is what makes the book trustworthy.
- The examples. D, W and the rest are small enough to compute by hand and are made to carry real theorems. Chapters 37 and 38, where an interval for one capacity is narrowed over two chapters until it closes at exactly 6, are as good a piece of mathematical exposition as I know at this level.
- The refusal to hide the research claims' status. Chapter 31 closes its summary with: "A calculation consistent with a theorem cannot establish its existence claim." Keep that sentence.

## On offering this as a course

The material in chapters 32–45 is, to my knowledge, not available anywhere else at this level: the standard treatments assume algebraic geometry and representation theory, and this one assumes determinants and limits. That is a contribution independent of the 2026 results, and it is ready to be taught now. The research chapters are ready to be taught as what they are, careful readings of stated theorems.

What stands between this text and a course is small and concrete: parts and openers, problems without solutions, a glossary, and one trial with real students whose difficulties are written down. [[Teaching units]] is a first draft of the plan. If the authors want a reader to draft part openers, unsolved problems or the "three settings" page for their revision, this wiki is the place to ask.
